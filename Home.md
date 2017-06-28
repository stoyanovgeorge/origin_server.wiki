# How to build a simple Origin Server wiki!

This wiki describes the steps you need to take if you want to build an origin server based on Ubuntu and NGINX. The current version which I am using of Ubuntu is 16.04, but in theory it should work on all other modern Linux distributions. My test setup is two servers, one acting as a source pushing the HLS chunks and the manifest file over HTTP PUT and a receiving server, which is acting as an origin server, storing the chunks, manifest files and also providing them to the end-users, which can watch the content either using VLC or some other player able to play the manifest.m3u8 file.

## NGINX Installation

First thing is to update your system and install NGINX. This could be done using the following command: 
```
sudo apt update
sudo apt upgrade -y && sudo apt dist-upgrade -y && sudo apt autoremove -y
sudo apt install nginx -y 
```

## NGINX configuration

### Confirm that the HTTP PUT method can be enabled on NGINX. 

You should see in the version that NGINX is compiled with HTTP DAV support. You can use the following code to confirm that: <br /><br />
`2>&1 nginx -V | grep with-http_dav_module`

In case that this support is enabled it should show you all the options enabled in NGINX and color in red the http_dav_module. If the command doesn't return anything it means that the DAV support is not enabled. In this case you need to compile NGINX with DAV support, but this is not covered in this tutorial.

### Create the target directory for the HLS chunks and manifest file upload and change its ownership:
```
sudo mkdir /var/www/html/vod
sudo chown -R www-data:www-data /var/www/html/vod
```

### Set upload file limit of the files in the NGINX configuration larger than 1Mb
Open the nginx.conf file with your preferred text editor:  <br />

`sudo vi /etc/nginx/nginx.conf` <br />

And add the following text: `client_max_body_size 50m;` within the http {} section, this will increase the limit of the upload files to 50Mb. 

### Enable the HTTP PUT method in NGINX configuration and enable an access list of the device/s with access to it. 

By default NGINX should disable the PUT method, so you need to explicitly enable it. You can do it by adding the following section in the `/etc/nginx/sites-available/default`  <br />

`sudo vi /etc/nginx/sites-available/default` <br />

Add the following section there: 

```
location /vod {

                dav_methods  PUT;

                limit_except GET HEAD {
                        allow 192.168.178.0/24;
                        deny  all;
                }
        }
```
So the above example is enabling the PUT method in the /var/www/html/vod folder only. The limit section is limiting the HTTP PUT access only to IPs from network 192.168.178.0/24 and deny HTTP PUT access from all other IPs, the latter will have access only to GET and HEAD methods. If you want to limit to only one IP you can use /32. For example: 192.168.178.101/32. More information on the subject can be found [here](https://www.digitalocean.com/community/tutorials/understanding-the-nginx-configuration-file-structure-and-configuration-contexts).

Now you need to confirm that the NGINX configuration is consistent and restart the nginx service in order to apply the changes:

```
sudo nginx -t
sudo service nginx restart
```

## FFMPEG installation and configuration

HTTP PUT support is enabled in FFMPEG version > 3.0. By default Ubuntu 16.04 comes with version 2.8.2 so you need to remove the current installation of FFMPEG if it is lower than 3.0. You can change the version number using the following command:  <br />

`ffmpeg -version` <br />

If the version is lower then 3.0 you need to re-install ffmpeg. You can do it using the following commands:

sudo apt purge fffmpeg -y && sudo apt autoremove -y
Add the PPA repository containing the latest version of FFMPEG. At the time of writing of this wili it is 3.3.2.1.
```
sudo add-apt-repository ppa:jonathonf/ffmpeg-3
sudo apt update && sudo apt install ffmpeg libav-tools x264 x265
```

## HLS transcoding with FFMPEG

You can see a full list of all available commands related with the HLS transcoding with the following command:  <br />
`ffmpeg -h muxer=hls`

So my code is the following:  <br /><br />
`ffmpeg -i input.mp4 -profile:v high -level 5.2 -s 1920x1080 -strict -2 -start_number 0 -hls_time 6 -hls_list_size 0 -f hls -method PUT http://192.168.178.100/vod/index.m3u8` <br />

Description of the command:
* -i input.mp4 - defines the input file
* -profile:v high - defines the H.264 profile
* -level 5.2 - defines the H.264 level
* -s 1920x1080 - sets the resolution 
* -stric -2 - is needed because of the experimental support of AAC
* -start_number 0 - defines the chunks starting number to be 0
* -hls_time 6 - sets the HLS chunk duration
* -f hls - sets the format of the output file
* -method PUT - defines the method. Please note that PUT is the default method. Here you can change the method to POST, but in this case you need to handle the HTTP POST requests and write them to the server using some custom script. 
* http://192.168.178.100/vod/index.m3u8 - sets the target directory. This will create index.m3u8 manifest file and index0.ts, index1.ts and so on TS chunk files. 