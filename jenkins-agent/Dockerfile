FROM debian:trixie

ARG VERSION=3283.v92c105e0f819

RUN apt-get -o Acquire::Retries=5 update && apt-get dist-upgrade -y && \
    (apt-get -o Acquire::Retries=5 install -y openjdk-21-jre git-lfs docker.io curl podman || \
     (apt-get -o Acquire::Retries=5 update && apt-get -o Acquire::Retries=5 install -y --fix-missing openjdk-21-jre git-lfs docker.io curl podman)) && \
    curl --create-dirs -k -fsSLo /usr/share/jenkins/agent.jar https://repo.jenkins-ci.org/public/org/jenkins-ci/main/remoting/${VERSION}/remoting-${VERSION}.jar && \
    curl --create-dirs -k -fsSLo /usr/local/bin/jenkins-agent https://raw.githubusercontent.com/jenkinsci/docker-inbound-agent/master/jenkins-agent && \
    chmod a+x /usr/local/bin/jenkins-agent && \
    mkdir -p ~/.config/containers && \
    echo 'unqualified-search-registries = ["docker.io", "quay.io"]' > ~/.config/containers/registries.conf && \
    echo '[engine]' >  ~/.config/containers/containers.conf && \
    echo 'cgroup_manager = cgroupfs' >>  ~/.config/containers/containers.conf && \
    echo 'events_logger = file' >>  ~/.config/containers/containers.conf && \
    apt-get remove --purge curl -y && \
    apt-get autoremove -y && apt-get clean && rm -rf /var/lib/apt/lists/*
