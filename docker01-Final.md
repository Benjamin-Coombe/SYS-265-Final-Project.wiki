[Home page](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/wiki)

`mkdir web`
`curl -sSL https://raw.githubusercontent.com/monicahq/docker/main/.examples/full/web/nginx.conf -o web/nginx.conf`

`curl -sSL https://raw.githubusercontent.com/monicahq/docker/main/.examples/full/web/Dockerfile -o web/Dockerfile`

Edit the `docker-compose.yml` file and paste my edited monica [docker-compose.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/SYS265/docker01/Monica-docker) file in there.

You may need to change the APP_KEY: If this is the case, use [Norton's password generator](https://my.norton.com/extspa/passwordmanager?path=pwd-gen) (or any 32-char key generator). Set the length to 32 and exclude punctuation.

as so:
![thisisimportant](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/assets/113048498/8170121a-ef0e-47f3-ae4b-85abbdadfc71)




In this same directory, `run docker-compose up -d` and `docker ps` to check if the process has run correctly. If so, go to docker01-michael:8085 and you should see the Monica setup page.

Run this command once: `docker-compose exec app php artisan setup:production`

Once this is done, follow the instructions on the webpage and enjoy Monica!

