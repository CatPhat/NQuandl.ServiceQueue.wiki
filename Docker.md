
Remove containers ([Source](http://stackoverflow.com/a/1814123)):  
``docker rm `docker ps --no-trunc -aq` ``
    

Run Redis Container ([Source](http://anandmanisankar.com/posts/docker-container-nginx-node-redis-example/)):  
``docker run -d --name redis -p 6379:6379 redis ``
    
Run Redis CLI via container:  
``docker run -it --rm --link redis:redis dockerfile/redis bash -c 'redis-cli -h redis' ``

