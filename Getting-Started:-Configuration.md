# Configuration
Once running, a web interface is available to view tally sources, devices, and other information at `/settings`: <http://127.0.0.1:4455/settings>
**This page is restricted by a username and password. The default username is `admin` and the default password is `12345`.**
You can change the security of this area by adding the following section to your `config.json` file:
```javascript
{
	"security":
	{
		"username_settings": "admin",
		"password_settings": "12345",
		"username_producer": "producer",
		"password_producer": "12345"
	}
}
```
