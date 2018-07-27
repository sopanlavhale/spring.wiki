
**Issue for tomcat ubuntu **

**Install tomcat**

**apt-get install tomcat8**

**Could not load the Tomcat server configuration at /Servers/Tomcat v8.0 Server at localhost-config. The configuration may be corrupt or incomplete. Could not load the Tomcat server configuration at /Servers/Tomcat v8.0 Server at localhost-config. The configuration may be corrupt or incomplete.**

**solution**

cd /usr/share/tomcat7

sudo ln -s /var/lib/tomcat7/conf conf

sudo ln -s /var/log/tomcat7 log

sudo ln -s /etc/tomcat7/policy.d/03catalina.policy conf/catalina.policy

sudo chmod -R a+rwx /usr/share/tomcat7/conf