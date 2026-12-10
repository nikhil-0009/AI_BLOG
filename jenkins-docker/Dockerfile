
FROM jenkins/jenkins:lts-jdk21

# Switch to root to configure the image
USER root

# Copy Docker CLI from the official Docker CLI image
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker

# Switch back to Jenkins user
USER jenkins
