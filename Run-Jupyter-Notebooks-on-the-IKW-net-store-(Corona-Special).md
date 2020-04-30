## How to run Jupyter Notebooks on the IKW net store (Corona Special

### 1. Connect to IKW net store

1. Create an ssh connection to the IKW with your login  
_e.g. ssh dguetlin@gate.ikw.uos.de_  
`ssh <YOUR_UOS_LOGIN>@gate.ikw.uos.de`

2. Locate to the conda folder and initialize it  
`source /net/store/nbp/projects/hyperscanning/study_project/programming_tools/miniconda3/bin/activate`

3. Activate our shared hyperscanning environment  
`conda activate hyperscanning`

4. Direct to the folder where you want to start your script  
`cd /net/store/nbp/projects/hyperscanning/study_project`  
_or:_  
`cd /net/store/nbp/projects/hyperscanning`

5. Open up a notebook port  
`jupyter notebook --no-browser --port=8889`


### 2. Access the IKW-based port from your computer 
1. Open up a second command shell on your laptop  
(from the other one, your jupyter notebook should be executed via the IKW ssh)
2. Give your laptop access to the IKW port  
`ssh -N -f -L localhost:8888:localhost:8889 <YOUR_UOS_LOGIN>@gate.ikw.uos.de`

> **If you get the following error:**  
 _`# bind: Address already in use`_  
 _`# channel_setup_fwd_listener_tcpip: cannot listen to port: 8888`_  
 _`# Could not request local forwarding.`_  
_then type:_  
`lsof -ti:8888 | xargs kill -9`  
_and repeat the previous command_


### 3. Open up the Jupyter Notebook from your browser 
1. Open Firefox, Chrome, Safari or whatever browser  
type the following into the browser window  
`localhost:8888`

> **If you're asked for a token in your browser:**    
_check your IKW ssh shell where you run the jupyter notebook, there's a statement printed like:_  
`http://localhost:8889/?token`=**`8b555caceefd2f1e55cf44e4c1a778e3216437509d436204`**  
_you can copy everything after the `token=` and paste it in there to gain access_

### QUICKSTART: Access to Jupyter on the IKW store  
_(Commands only)_

1. In the first bash terminal  
`ssh <YOUR_UOS_LOGIN>@gate.ikw.uos.de`  
`source /net/store/nbp/projects/hyperscanning/study_project/programming_tools/miniconda3/bin/activate`  
`conda activate hyperscanning`  
`cd /net/store/nbp/projects/hyperscanning/study_project`. 
`jupyter notebook --no-browser --port=8889`  

2. In the second bash terminal 
`ssh -N -f -L localhost:8888:localhost:8889 <YOUR_UOS_LOGIN>@gate.ikw.uos.de`  

3. In your internet browser  
`localhost:8888`
