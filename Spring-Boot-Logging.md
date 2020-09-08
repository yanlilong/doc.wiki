## Spring Boot Logging
Don't use logging framework, but use logging facade slf4j to plug in the desired logging framework at deployment time 

Use Case
A spring boot project need logging

### Log4j or Log4j2
Log4j2 is an upgrade to Log4j

### Spring Boot Configuration

1. add dependency for Log4j2

`<dependency>`

`<groupId>org.springframework.boot</groupId>`

			
`<artifactId>spring-boot-starter-web</artifactId>`
			
`<exclusions>`
				
`<exclusion>`
					
`<groupId>org.springframework.boot</groupId>`
					
`<artifactId>spring-boot-starter-logging</artifactId>`
				
`</exclusion>`
			
`</exclusions>`
		
`</dependency>`
		
`<dependency>`
			
`<groupId>org.springframework.boot</groupId>`
			
`<artifactId>spring-boot-starter-log4j2</artifactId>`
		
`</dependency>`

The config 