## Your Choice:
* `Develop on Windows` or  
* `Develop directly on Raspberry Pi`  

_____

### Windows
   
##### 1. Download and Install

- Visual Studio: <https://www.visualstudio.com/de-de/products/visual-studio-community-vs.aspx>
- Mono: <http://www.mono-project.com/download/#download-win>

##### 2. Create Visual Studio Profile
<https://nbevans.wordpress.com/2013/02/13/targeting-mono-in-visual-studio-2012/>
    
Run an elevated CMD. Don't forget to change the path to your actual Mono installation.  
```cmd   
* cd "C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0\Profile"   
* mklink /d Mono "C:\Program Files (x86)\Mono\lib\mono\4.0"  <-- change this  
* cd Mono   
* mkdir RedistList   
* cd RedistList   
* notepad FrameworkList.xml
```   
   
Paste this and save:      
```xml   
<?xml version="1.0" encoding="UTF-8"?>   
<FileList ToolsVersion="4.0" RuntimeVersion="4.0" Name="Mono 2.10.9 Profile" Redist="Mono_2.10.9">   
</FileList>   
```   
##### 3. Import the two `*.reg` files included in this repo.   
##### 4. Open RPi.I2C.Net.sln with a double click.

Part 1 is finished now.

#### Raspbian / Linux

Comming soon.