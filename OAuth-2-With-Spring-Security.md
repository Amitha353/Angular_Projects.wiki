### OAuth Application Secured with Google and Github

##### Create a Spring Boot Application with following dependencies:

    <dependencies>
               <dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-thymeleaf</artifactId>
		</dependency>
		
                <dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-oauth2-client</artifactId>
		</dependency>
		
                <dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
		
               <dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-oauth2-client</artifactId>
		</dependency>
		
               <dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-oauth2-jose</artifactId>
		</dependency>
		
                <dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		
                <dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-test</artifactId>
			<scope>test</scope>
		</dependency>
	</dependencies>
* Update the index.html file within Properties/Static folder

#### Create Client-Id and Secret-Key for Google
 -> google.developers.console
 -> Credentials
 -> Web Applications
 -> Redirect URL and Host URL
 -> Save
 -> Retrieve the Client-Id and Client-Secret-Key

#### Create Client-Id and Secret-Key for Github
-> https://github.com/settings/developers
-> New OAuth applications
-> Provide application Name, host url and re-direct url
-> Save
-> Retrieve the Client-Id and Client-Secret-Key
