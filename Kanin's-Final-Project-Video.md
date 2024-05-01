# Overview
This page provide's an overview of Kanin McGuires contribution to the AESD Final Project</br>

## Video Outline</br>
See [Video](https://drive.google.com/file/d/1EeTui6k-ycuFauToX5nkhWRkZqKwAfFy/view?usp=sharing)

## The video demonstrates:</br>
The setup of aesdsocket to be compatable with fetching from a database and transmitting data back.</br>
The setup and running of simulate.py which inserts dummy data into the database to be transmitted, also create the database.</br>
The setup/usage of the UI to graph the data recieved over the socket.</br>

## Challenges
My most difficult challenge when implementing this project were:</br>
Challenge 1 faced in this project came mostly from libraries and buildroot integration. Making everything work together and import and use proper libraries came as a challenge to make it exactly correct, caused a lot of churn/debugging back and forth before finding success.</br>
Challenge 2 came mainly in socket integration, when first doing the aesd socket parts the raspberry pi was directly hooked up to my pc and so it had a IPV6 address, once I was able to interface via ssh through the usage of that address I was looking to get socket communication working. It turns out that the IPV6 address was the issue and that it did not like to execute sockets using it even though the SSH was working the sockets were not. This lead to having to get a network splitter to hook it up directly to the network. Once that was complete I was able to run some aesd socket testing and get successful communication back and forth.</br>

## Lessons Learned</br>
The most important topics I learned from this project were:</br>
Lesson 1: I gained a deeper understanding of buildroot and generally about libraries and how they are added, used and integrated.</br>
Lesson 2: I gained a deeper understanding of sockets and socket communication, I was able to do the socket work earlier in the semester but did not gain that true understanding until going through it more in depth and having to go down different paths when trying to debug why sockets were not working.</br>
Lesson 3: I gained a further understanding with making user interfaces, I have done user interfaces before but previously found difficulty with making different tabs in an interface to separate items. I was able to deepen my knowledge of pyQT and develop a user interface that proactively has different tabs, communicates with a socket, and updates periodically.</br>