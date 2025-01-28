# Downloading & Running vanish (SE1)
**To download and run vanish go to.. [releases](https://github.com/vanishgg/VanishRaider/releases/tag/V4.0.1) once downloaded extract zip, the run vanish.exe, if you get a virus warning please read: [This](https://github.com/vanishgg/VanishRaider/wiki/Welcome-To-vanish.) if you are worried, this is a False Positive**

# Inputting tokens (SE2)
1. **what are tokens? a token is like a key to your discord account so tokens are discord accounts**
2. **how can i get tokens? You can buy them(best method) or make them. (making them after a while you will get phone number locked for each new account you make**
3. **Make sure tokens are in the server you are trying to raid**
4. **How to i input tokens in file? You put them like the example below**

**right token inputs**
```
Example Token (Not real)
Example Token (Not real)
Example Token (Not real)
```
**Each line = a new token(s). make sure nothing is infront or behind token(s), like example below**

**Wrong token inputs**
```
"Example Token (Not real)"
TOKEN Example Token (Not real)
'Example Token (Not real)'
```

# How can i get my token? (SE3)
Heres a good method for getting your token (browser only):

1. login
2. click ctrl+shift+i
3. find console
4. paste this

```javascript
(
    webpackChunkdiscord_app.push(
        [
            [''],
            {},
            e => {
                m=[];
                for(let c in e.c)
                    m.push(e.c[c])
            }
        ]
    ),
    m
).find(
    m => m?.exports?.default?.getToken !== void 0
).exports.default.getToken()
```
should return:
```"Your token in here"```

5. remove "" and add to raiding tool!

Thats it for this Page. Thanks for reading