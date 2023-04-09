```javascript
const MicrosoftAuth = minecraftAuth.MicrosoftAuth;

let account = new minecraftAuth.MicrosoftAccount();
MicrosoftAuth.setup({appID:"747bf062-ab9c-4690-842d-a77d18d4cf82"});
let code = await MicrosoftAuth.listenForCode();

if(code !== undefined){
   await account.authFlow(code);
}
```
You need appID in order for it to work. You can use the provided one (only works with `http://localhost:8080/token` redirect url) or use your own one. In order to get it you need to:
* Create azure application in App Registrations
* Set it type to Mobile and desktop applications
* Add redirect url(s) for example: `http://localhost:8080/token`
* Put this application id in the setup function.

![image](https://user-images.githubusercontent.com/54410730/230785593-0b3cb7f8-9586-4855-9f21-37b3dce855ac.png)

