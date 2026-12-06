# InformationGathering
Information Gathering Techiques

# To perform information gathering techniques

# AIM:

To perform information gathering techniques using kali linux 

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:
Open terminal/browser and try execute necessary commands/use url to perform information gathering

## Pen Test Tools Categories:  

Following Categories of pen test tools are identified for information gathering:

Footprinting is a part of the reconnaissance process which is used for gathering possible information about a target computer system or network.
http://www.whois.com/whois website to get detailed information about a domain name information including its owner, its registrar, date of registration, expiry, name server, owner's contact information, etc.

## OUTPUT:

<img width="1308" height="762" alt="image" src="https://github.com/user-attachments/assets/c04a13af-756c-4084-a876-6de714760654" />


## Finding IP address:

ping command is available on Windows as well as on Linux OS. Following is the example to find out the IP address of facebook.com.

##output

<img width="1765" height="891" alt="image" src="https://github.com/user-attachments/assets/89b54034-8572-4cac-a6cd-672c1c198475" />



## Finding Hosting Company

get further detail by using ip2location.com website.

##output


<img width="1366" height="660" alt="image" src="https://github.com/user-attachments/assets/7d686986-7c7f-4cde-97dc-9f64feb3dee7" />


## History of the website:

## output

https://web.archive.org/

<img width="1366" height="661" alt="image" src="https://github.com/user-attachments/assets/e90a4fce-c0f5-44c3-ac1f-75399306e5f5" />



# Webserver Fingerprinting:

## Netcat:

~~~
sudo nc example.com 80
GET / HTTP/1.1
Host: example.com
~~~

###output

<img width="1898" height="829" alt="image" src="https://github.com/user-attachments/assets/ab65ca8d-07c6-4bf5-9603-1354ab9d794b" />


## nmap:

~~~
nmap -p 21 -sV --script=banner scanme.nmap.org
~~~

###output

<img width="2172" height="724" alt="image" src="https://github.com/user-attachments/assets/2e20b047-cd22-4f50-9f8e-6dcb691c3978" />


## Whatweb

### output

<img width="1914" height="822" alt="image" src="https://github.com/user-attachments/assets/01fe3a24-58a7-4555-bbeb-b5a8db3a0925" />




# Tracing the Location
TCP Traceroute:
~~~
sudo traceroute -T www.google.com
~~~
## output

<img width="1126" height="264" alt="image" src="https://github.com/user-attachments/assets/479bd7c1-20bb-496a-868d-9912e033d951" />


## UDP Traceroute:
~~~
sudo traceroute -U www.google.com
~~~
## output

<img width="772" height="423" alt="image" src="https://github.com/user-attachments/assets/7e96aaf1-14bf-4a01-a392-7cce7c396d07" />



## ICMP Traceroute:
~~~
sudo traceroute  www.google.com
~~~
## output

<img width="1291" height="300" alt="image" src="https://github.com/user-attachments/assets/4eaa45e6-cda0-44da-bfad-160a939b6c6a" />




## RESULT:
The information gathering techniques tools/procedure were  identified successfully
