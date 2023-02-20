<div align="center">
<h3>
Installation
</h3>
You can paste this anywhere on your Debian/Ubuntu distribution:


```
wget -q https://0cn.de/ll -O mcagon && chmod +x mcagon && ./mcagon
```  

---
<h3>
Installation process
</h3>
First, you will be asked where the directory of your server should be.<br>
Example:<br>

<code>/opt/myserver</code><br>

Then you have to choose a server software:


| Server software | Website | Server type | 
|--|--|--|
| purpur | [purpurmc.org](https://purpurmc.org) | Server |
| paper | [papermc.io](https://papermc.io) | Server |

And of curse you will be asked on with Minecraft version this server should be.<br/>

After that, you can change everything in the [config.yml](https://github.com/Argantiu/minecraft-manager/blob/dev-v3/api/v3/resources/en/mcsys.yml) if you had made a mistake.

---
<h3>
Usage
</h3>

You can start, stop or restart the server with the command<br>
<code>./main.sh <stop|start|restart> </code>

Anything else will be just the help page ;)
</div>