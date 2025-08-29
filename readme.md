## The Architecture :
<img src="image.png">

## Some important configurations for Jenkins:

- Jenkins doesn't know docker, so install Docker Pipeline plugin from the UI.
- Docker CLI doesn't exist in Jenkins container, so we gotta make it available from our host machine (mine being WSL).
- Then create a connection/tunnel to allow Jenkins container send commands to Docker engine running on our host machine.
- Then to use docker socket (the channel we just created) jenkins needs permissions granted via adding it to docker group.
- Use this command to do all that :
```bash
docker run \
  -d \
  -p 8080:8080 \
  -p 50000:50000 \
  --name jenkins \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v $(which docker):/usr/bin/docker \
  --group-add $(grep docker /etc/group | cut -d: -f3) \
  jenkins/jenkins:lts-jdk17
```