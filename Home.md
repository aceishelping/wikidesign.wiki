# Local Setup Guide 

***

<details><summary><a href="https://github.com/aceishelping/wikidesign/wiki/Common-Errors:">🔧 <b> Common Errors</b> </a></summary>

_Upon encountering errors, please refer to the Troubleshooting Page_

</details>

## Mandatory Software

_Install the required tools below_

| Tool      |version| Step      |
| :-------: | :--:  | :---:     |
| Zoom      |   |[**Download**](https://zoom.us/download)|
|VsCode     |   |[**Download**](https://code.visualstudio.com/download)|
|TablePlus  |   |[**Download**](https://tableplus.com/)
|Node.js    |latest LTS ver (20.10.0)| [**Download**](https://tableplus.com/)
|Docker     | | [**Download**](https://www.docker.com/products/docker-desktop/)
|Homebrew   | |[**MACOS: Download**](https://docs.brew.sh/Installation)<br>[**LINUX: Download**](https://docs.brew.sh/Installation)

<br>

***
# Step 1:

### 🅰️ - If you have Python already installed:
#### 1. Before moving forward, verify if using Python Version 3.11: 
```bash
python --version
python3 --version
homebrew list
```
_You should expect to see: **Python 3.11.x** after executing all these commands_ 
<br>
<i> If Python 3.11.x is indeed already installed move onwards in the guide and skip reinstallation step B. </i>

#### 2. If python is not a version 3.11, it may cause issues. 
One can remove their current version of Python (if installed with Homebrew):

<div style="margin-left: 20px;">
    <details>
        <summary><b>If installed using HomeBrew:</b></summary>
        Run the following commands to uninstall Python using Homebrew:
        <pre><code>brew uninstall python@3.x  # Replace 3.x with the specific version
python3 --version
brew cleanup</code></pre>
<p><i>If successfully deleted you should encounter a python unable to be located error</i><p>
<i>Proceed to reinstallation in 🅱️  </i>

   </details>
</div>

<details><summary> <b> Otherwise refer too:</b> 🔧<a href="https://github.com/aceishelping/wikidesign/wiki/Common-Errors:"> <b>Common Errors</b> </a></summary>

_Upon encountering errors, please refer to the Troubleshooting Page_ </details>

<br><br>


### 🅱️ - Python is not installed
Since python has either not been installed or been uninstalled. 
Run the command below to install the correct Python version using homebrew:
<div>
<pre><code> brew install python@3.11 </code><pre>
</div>

***
# Step 2:







