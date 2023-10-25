# Frequently Asked Question

### **Q: How to change the timezone?**

Go to your app services > Configuration > Timezone.
Edit the timezone to something you like: Europe/Amsterdam
![image](https://github.com/almenscorner/intunecd-monitor/assets/66790322/a426e4f8-27d2-4ac1-a9cc-78c953af7fcb)
Save the settings and restart your app services. Beware: Your schedules that are already present will still be using the old timezone.

***

### **Q: How do I update IntuneCD Monitor?**
Just restart the App Service, the App Service will pull the latest image upon reboot and update itself.

***

### **Q: My tasks are not cancelling, why?**
Make sure that your "Deployment Center" config on the App Service matches what is in the [docker-compose-azure.yml](https://github.com/almenscorner/intunecd-monitor/blob/main/docker-compose-azure.yml) file.

***

### **Q: IntuneCD failed to run update or backup, now what?**
Check the log stream on the App Service for additional information on what went wrong.