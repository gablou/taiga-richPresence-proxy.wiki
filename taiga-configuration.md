- Open Taiga setting (Tools/settings)

- In the sharing menu.
You need to activate the http sharing.

![taiga sharing](https://raw.githubusercontent.com/gablou/taiga-richPresence-proxy/master/doc/taigasharing.png)

HTTP request format string should be OK by default. For reference I use the following one:
`user=%user%&name=%title%&ep=%episode%&eptotal=$if(%total%,%total%,?)&score=%score%&picurl=%image%&playstatus=%playstatus%`

- In the recognition menu. You can tweak parameters as it will determine when taiga will send the http notification.
  - I reduce the delay to 20s and remove the ask confirmation (otherwise you will need to validate before the notification is sent)

![reconition config](https://raw.githubusercontent.com/gablou/taiga-richPresence-proxy/master/doc/taigareco.png)