Welcome to the davidbhon fork of CMSgov/dpc-app wiki!

Also for all NOOBs, here is the March 2022 Onboarding Guide: https://docs.google.com/document/d/1tsqD7CK0sgCfWD8fIn4hGyDNMWsaDGOvKLy8a2yk_IY

---

First Sprint of March 2022, Tianna's gdoc ... Entitled "BCDA/DPC Software Implementation Philosophy"

https://docs.google.com/document/d/1sJEjvKLlpwNFHeQL1g_fKJzNvhheZCexL2osaBrYQR4

---

Other sites of interest: 

https://sandbox.bluebutton.cms.gov/

---

Tools -- see Professor Dr. Gage 3 page table PDF ...

Would be nice to try AWS Step Functions.


https://github.com/davidbhon/CMSgovTech/blob/main/dpc-tech-list.pdf

---

Local development sandbox using containers -- https://faun.pub/how-to-install-simultaneously-docker-and-podman-on-rhel-8-centos-8-cb67412f321e

Using KVM -- https://github.com/davidbhon/KVMscripts.git

Local Jenkins: https://www.jenkins.io/doc/book/installing/linux/

    hon@eviz:~/mar2022$ sudo -i
    [sudo] password for hon:
    (base) root@eviz:~# systemctl enable jenkins
    Synchronizing state of jenkins.service with SysV service script with /lib/systemd/systemd-sysv-install.
    Executing: /lib/systemd/systemd-sysv-install enable jenkins
    (base) root@eviz:~# systemctl start jenkins.  
    (base) root@eviz:~# systemctl status jenkins
    * jenkins.service - Jenkins Continuous Integration Server
     Loaded: loaded (/lib/systemd/system/jenkins.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2022-03-24 11:18:42 CDT; 20min ago
    Main PID: 149520 (java)
      Tasks: 71 (limit: 38501)
     Memory: 3.0G
     CGroup: /system.slice/jenkins.service
     `-149520 /usr/bin/java -Djava.awt.headless=true -jar /usr/share/java/jenkins.war --webroot=/var/cache/jenkins/war --httpPort=8080

    Mar 24 11:18:23 eviz.biz jenkins[149520]: This may also be found at: /var/lib/jenkins/secrets/initialAdminPassword
    Mar 24 11:18:23 eviz.biz jenkins[149520]: *************************************************************
    Mar 24 11:18:23 eviz.biz jenkins[149520]: *************************************************************
    Mar 24 11:18:23 eviz.biz jenkins[149520]: *************************************************************
    Mar 24 11:18:42 eviz.biz jenkins[149520]: 2022-03-24 16:18:42.194+0000 [id=85]        INFO        jenkins.InitReactorRunner$1#onAttained: Complete>
    Mar 24 11:18:42 eviz.biz jenkins[149520]: 2022-03-24 16:18:42.246+0000 [id=32]        INFO        hudson.lifecycle.Lifecycle#onReady: 
    Jenkins is f>
    Mar 24 11:18:42 eviz.biz systemd[1]: Started Jenkins Continuous Integration Server.
    Mar 24 11:18:42 eviz.biz jenkins[149520]: 2022-03-24 16:18:42.741+0000 [id=107]        INFO        h.m.DownloadService$Downloadable#load: Obtained>
    Mar 24 11:18:42 eviz.biz jenkins[149520]: 2022-03-24 16:18:42.742+0000 [id=107]        INFO        hudson.util.Retrier#start: Performed the action>
    Mar 24 11:18:42 eviz.biz jenkins[149520]: 2022-03-24 16:18:42.746+0000 [id=107]        INFO        hudson.model.AsyncPeriodicWork#lambda$doRun$1: >

***
