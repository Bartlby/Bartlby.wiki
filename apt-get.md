Output Path 
on debian based systems!!


add the following line to your **/etc/apt/sources.list**

	
	deb http://www.bartlby.org/cvs/packages/debian/i386/ ./


after that do:

	
	apt-get update
	apt-cache search bartlby


`<note important>`
for different ARCH just replace i386 with yours :-) and hopefully its available
`</note>`
