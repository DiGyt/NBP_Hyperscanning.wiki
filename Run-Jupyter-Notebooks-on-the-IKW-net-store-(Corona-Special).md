## How to run Jupyter Notebooks on the IKW net store (Corona Special

Follow these three steps to get acess to a jupyter notebook run from an IKW computer without needing to 
install anything on your computer.
After you've done this once, you can use the quickstart at the bottom of the page (where only the commands
are listed).

### Step 1: Connect to IKW net store

(other NBP computer to work on: Helike)

1. Create an ssh connection to the IKW computer "cippy11" with your UOS user login (e.g. _username=dguetlin_) 
and create a port so you can later access it via browser:
```bash
username=<uos_login>
ssh -o ProxyCommand="ssh -W %h:%p $username@gate.ikw.uos.de" $username@cippy11
```
> **If you get an error looking like this, just type "yes":**  
_The authenticity of host 'cippy11 (<no hostip for proxy command>)' can't be established.
ECDSA key fingerprint is XXXXXX.
Are you sure you want to continue connecting (yes/no/[fingerprint])? Host key verification failed._

2. Locate to the conda folder and initialize it  
```bash
source /net/store/nbp/projects/hyperscanning/study_project/programming_tools/miniconda3/bin/activate
```

3. Activate our shared hyperscanning environment  
```bash
conda activate hyperscanning
```

4. Direct to the folder where you want to start your script
```bash
cd /net/store/nbp/projects/hyperscanning/study_project
```
_or:_  
```bash
cd /net/store/nbp/projects/hyperscanning
```

5. Open up a notebook port  
```bash
jupyter notebook --no-browser --port=8889
```

### Step 2: Get access to the ikw port from your local computer

1. open up a second command shell on your laptop (from the other one, your jupyter notebook should be executed via the IKW ssh)

2. give your laptop access to the IKW port
```bash
username=<uos_login>
ssh -o ProxyCommand="ssh -W %h:%p $username@gate.ikw.uos.de" -N -f -L localhost:8888:localhost:8889 $username@cippy11
```

> **If you (at some point) get the following error:**  
 _`# bind: Address already in use`_  
 _`# channel_setup_fwd_listener_tcpip: cannot listen to port: 8888`_  
 _`# Could not request local forwarding.`_  
_then type:_  
`lsof -ti:8888 | xargs kill -9`  
_and repeat the previous command_

### Step 3: Open up the Jupyter Notebook from your browser 
1. Open Firefox, Chrome, Safari or whatever browser  
type the following into the browser window  
`localhost:8888`

> **If you're asked for a token in your browser:**    
_check your IKW ssh shell where you run the jupyter notebook, there's a statement printed like:_  
`http://localhost:8889/?token`=**`8b555caceefd2f1e55cf44e4c1a778e3216437509d436204`**  
_you can copy everything after the `token=` and paste it in there to gain access_



***

### QUICKSTART: Access to Jupyter on the IKW store  
_(Commands only)_

1. In your first bash terminal  

```bash
username=<uos_login>
ssh -o ProxyCommand="ssh -W %h:%p $username@gate.ikw.uos.de" $username@cippy11
source /net/store/nbp/projects/hyperscanning/study_project/programming_tools/miniconda3/bin/activate
conda activate hyperscanning
cd /net/store/nbp/projects/hyperscanning/study_project
jupyter notebook --no-browser --port=8889
```

2. In your second bash terminal
```bash
username=<uos_login>
ssh -o ProxyCommand="ssh -W %h:%p $username@gate.ikw.uos.de" -N -f -L localhost:8888:localhost:8889 $username@cippy11
 
```

3. In your internet browser  
`localhost:8888`
