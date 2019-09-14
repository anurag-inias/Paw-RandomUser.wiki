In Paw's extension directory (`Preferences ‣ Extensions` and hit the `Open Extensions Directory` button) run the following
 
```Shell
rm -f randomUsers.js
touch randomUsers.js
echo 'module.exports = ' > randomUsers.js
curl -s https://randomuser.me/api?results=5000 >> randomUsers.js
```