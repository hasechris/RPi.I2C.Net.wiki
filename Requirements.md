# Requirements

## Windows
   
### 1. Download and Installs

- Visual Studio: <https://www.visualstudio.com/de-de/products/visual-studio-community-vs.aspx>
- Mono: <http://www.mono-project.com/download/#download-win>

### 2. Create Visual Studio Profile
<https://nbevans.wordpress.com/2013/02/13/targeting-mono-in-visual-studio-2012/>

Zusammengefasst:   
Run an elevated CMD then  

* `cd "C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework\.NETFramework\v4.0\Profile"`   
* `mklink /d Mono "C:\Program Files (x86)\Mono-2.10.9\lib\mono\4.0"`  
* `cd Mono`   
* `mkdir RedistList`   
* `cd RedistList`   
* `notepad FrameworkList.xml`   
   
d   