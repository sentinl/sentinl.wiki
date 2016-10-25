## Frequently Asked Questions

### Project
##### Q: What does **KaaE** mean?
KaaE stands for **K**ibana **A**lert **A**pp for **E**lasticsearch

---

##### Q: Is KaaE a finished product?
KaaE is fully functional but still under heavy development and is provided as-is.<br>Use at your own risk!

---

##### Q: Is KaaE a Watcher clone?
KaaE is a Kibana application and its core scheduler runs within the Kibana server and is controlled with a dedicated UI, while Elastic Watcher is a head-less, Elasticsearch plugin and runs inside of Elasticsearch _(and requires a commercial license to function past trial)_

KaaE is not a Watcher clone per-se, but it does share concepts and configuration style with Elastic Watcher to ease the pain of users migrating between the two solutions and could potentially be used to manage Elastic Watcher alerts. 


---

##### Q: How can I help?
KaaE is Open-Source and anyone can tremendously help the project by contributing code, testing, hunting bugs and extending documentation. Non technical user? Help us by spreading the word about our solutions with a blog post, tweet or by sharing your experience using it.

---
### Technical

##### Q: Emails are not being sent - Why?
KaaE uses the ```emailjs``` npm module to ship out emails. The module requires a correct message formed, so make sure your configuration includes a valid FROM and TO as well as proper authentication method for your mail relay. In case of doubts, please refer to the [project documentation](https://github.com/eleith/emailjs)

---

##### Q: Reports are not being generated - Why?
KaaE uses the ```node-horseman``` npm module to control ```PhantomJS``` at the core of this feature. The module requires ```PhantomJS``` being pre-installed on the system running KaaE and Reports.

---

##### Q: Can I disable a watcher without deleting it?
Sure! Just set watcher parameter ```_source.disable: true``` and KaaE will bypass it entirely.

---
