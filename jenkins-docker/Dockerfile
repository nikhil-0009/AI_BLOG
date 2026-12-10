
FROM jenkins/jenkins:lts-jdk21

# Switch to root to configure the image
USER root

# Copy Docker CLI
COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker

# Create Docker CLI plugin directory
RUN mkdir -p /usr/local/lib/docker/cli-plugins

# Copy Docker Compose plugin
COPY --from=docker:cli /usr/local/libexec/docker/cli-plugins/docker-compose /usr/local/lib/docker/cli-plugins/docker-compose

# Switch back to Jenkins user
USER jenkins
