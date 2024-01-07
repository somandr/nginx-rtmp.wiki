# Creating an RTMP Server on Mac OS for Social Media Multistreaming Using Nginx and Stunnel.

### This is a complete guide on how to Live Stream to several platforms simultaneously (Simulcast) directly from your Mac, free and without third-party software.

Also, this tutorial also shows you how to convert RTMP to RTMPS for Facebook and Instagram using [Stunnel](https://www.stunnel.org/).

_Real-Time Messaging Protocol (RTMP) is a protocol for streaming audio, video, and data over the internet. It's widely used in broadcasting and can be utilized for streaming on social media platforms (Youtube, Facebook, Instagram, Twich etc). In this guide, we will walk you through the process of setting up an RTMP server on Mac OS using [Nginx](https://docs.nginx.com/nginx/admin-guide/installing-nginx/installing-nginx-open-source/), a popular open-source web server, and [Stunnel](https://www.stunnel.org/), a utility that provides universal TLS/SSL and tunneling RTMPS, which is RTMP over a TLS/SSL connection for Facebook and Instagram video live streaming._

## Prerequisites
Before we begin, ensure that you have the following:

* A Mac computer with the latest version of Mac OS installed.
* Administrator access to install and configure software.
* A stable internet connection.

## Step 1: Installing Homebrew
[Homebrew](https://brew.sh/) is a package manager for Mac OS that simplifies the installation of software. If you haven't installed Homebrew yet, you can do so by running the following command in your terminal:

`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`