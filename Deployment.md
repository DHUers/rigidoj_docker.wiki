1. Enable cross-ptracing throughout all processes: put `ptrace peer=@{profile_name}` in the docker apparmor profile `/etc/apparmor.d/abstractions/base` & restart the apparmor service: `sudo service apparmor restart`. [OR you should disable the feature `run in sandbox` of RigidJudge]
2. Prepare directory: `mkdir /var/rigidoj` & `cd /var/rigidoj`
3. Clone the RigidOJ Docker: `git clone https://github.com/DHUers/rigidoj_docker.git`
4. Copy the samples and modify the passwords in them: `cp samples/* containers/*`
4. Bootstrap data container: `./launcher bootstrap data`
5. Fetch the ip address of the data container: `./launcher enter data` & `ifconfig`
6. Edit the web-only and judger config files and replace the hosts: `vi containers/web-only.yml` & `vi containers/judger.yml`
7. Bootstrap web-only container and judger container: `./launcher bootstrap web-only` & `./launcher bootstrap judger`
8. Enjoy the RigidOJ system.