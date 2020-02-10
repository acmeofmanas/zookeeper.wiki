[root@cdhmn03 zookeeper]# cat dockerfile entrypoint.sh
FROM docker.io/centos:centos7

ENV JAVA_HOME=/opt/java
ENV PATH=$JAVA_HOME/bin:$PATH
ENV tickTime=2000
ENV dataDir=/var/lib/zookeeper/
ENV dataLogDir=/var/log/zookeeper/
ENV clientPort=2181
ENV initLimit=5
ENV syncLimit=2
#
#COPY repo/base.repo /etc/yum.repos.d/
#COPY repo/1593288407078963060-key.pem /etc/pki/entitlement/
#COPY repo/1593288407078963060.pem /etc/pki/entitlement/
#COPY repo/katello-server-ca.pem /etc/rhsm/ca/katello-server-ca.pem
##COPY repo/RPM-GPG-KEY-redhat-release /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

COPY imply-3.2.0.tar.gz /tmp/
#RUN mkdir /opt/java
#COPY java /opt/java
ADD jdk1.8.0_121 /opt/java
#COPY tls-ca-bundle.pem /var/tmp/

USER root
WORKDIR /opt
RUN chmod 777 /tmp/imply-3.2.0.tar.gz \
&& tar xvf /tmp/imply-3.2.0.tar.gz \
&& rm -rf /tmp/imply-3.2.0.tar.gz

#CMD [ "/bin/bash" ]
ADD entrypoint.sh /usr/share/entrypoint.sh
RUN chmod +x /usr/share/entrypoint.sh
#
ENTRYPOINT ["/usr/share/entrypoint.sh"]
#!/bin/bash

# the first argument provided is a comma-separated list of all ZooKeeper servers in the ensemble:
export ZOOKEEPER_SERVERS=$1
# the second argument provided is vat of this ZooKeeper node:
export ZOOKEEPER_ID=$2

# create data and blog directories:
mkdir -p $dataDir
mkdir -p $dataLogDir

# create myID file:
echo "$ZOOKEEPER_ID" | tee $dataDir/myid

# now build the ZooKeeper configuration file:
ZOOKEEPER_CONFIG=
ZOOKEEPER_CONFIG="$ZOOKEEPER_CONFIG"$'\n'"tickTime=$tickTime"
ZOOKEEPER_CONFIG="$ZOOKEEPER_CONFIG"$'\n'"dataDir=$dataDir"
ZOOKEEPER_CONFIG="$ZOOKEEPER_CONFIG"$'\n'"dataLogDir=$dataLogDir"
ZOOKEEPER_CONFIG="$ZOOKEEPER_CONFIG"$'\n'"clientPort=$clientPort"
ZOOKEEPER_CONFIG="$ZOOKEEPER_CONFIG"$'\n'"initLimit=$initLimit"
ZOOKEEPER_CONFIG="$ZOOKEEPER_CONFIG"$'\n'"syncLimit=$syncLimit"
# Put all ZooKeeper server IPs into an array:
IFS=', ' read -r -a ZOOKEEPER_SERVERS_ARRAY <<< "$ZOOKEEPER_SERVERS"
export ZOOKEEPER_SERVERS_ARRAY=$ZOOKEEPER_SERVERS_ARRAY
# now append information on every ZooKeeper node in the ensemble to the ZooKeeper config:
for index in "${!ZOOKEEPER_SERVERS_ARRAY[@]}"
do
    ZKID=$(($index+1))
    ZKIP=${ZOOKEEPER_SERVERS_ARRAY[index]}
    if [ $ZKID == $ZOOKEEPER_ID ]
    then
        # if IP's are used instead of hostnames, every ZooKeeper host has to specify itself as follows
        ZKIP=0.0.0.0
    fi
    ZOOKEEPER_CONFIG="$ZOOKEEPER_CONFIG"$'\n'"server.$ZKID=$ZKIP:2888:3888"
done
# Finally, write config file:
echo "$ZOOKEEPER_CONFIG" | tee imply-3.2.0/conf/zk/zoo.cfg

# start the server:
/bin/bash imply-3.2.0/bin/run-zk
[root@cdhmn03 zookeeper]#