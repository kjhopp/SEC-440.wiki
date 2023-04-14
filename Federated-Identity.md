## Overview of Steps for the Lab
**Step 1**: Create an OAuth “test” app on Github  
**Step 2**: Configure a Flask webapp on xubuntu-wan that uses the Github OAuth “Test” app  
**Step 3**: Monitor the OAuth process using Firefox Developer mode  
**Step 4**: Create an OAuth “prod” app on Github  
**Step 5**: Clone and update the Flask app to an AWS EC2 instance - and configure to use the OAuth “Prod” app  

## Step 1 -Create OAuth “Test” App in Github
OAuth Settings in Github  
* Under Settings->Developer Settings, Create an OAuth Application in Github which will generate
  * A client ID (this is public)
  * A client Secret
  * You will need to specify the Home Page and Callback URL of your application
![image](https://user-images.githubusercontent.com/56058382/232133803-0886a475-3bae-4124-b752-2f87c9ad3f9e.png)  

## Step 2: Get your Test  environment up and running.  
> Create a Flask web app to run under python3's “venv” module using this [code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example)  
* Install necessary packages:
  * `apt install python3-pip build-essential libffi-dev python3-dev` 
  * `python3-setuptools libssl-dev`
  * `apt install python3.10-venv`
  * Use pip to install python package virtualenv
  * `pip3 install virtualenvwrapper`
* Customize the Flask app
  * Mkdir oauthlab and cd to that directory
  * Create a creds.json file  
  `{`   
      `"client_id":"potato",`  
      `"client_secret":"carrot",`  
      `"authorization_base_url":"https://github.com/login/oauth/authorize",`  
      `"token_url":"https://github.com/login/oauth/access_token"`  
  `}`  
  * Replace potato with the client id from the oauth Test app
  * Replace carrot with the client secret generated from the oauth Test app
* Create your webapp.py file
  * Copy [Flask Web App Code](https://requests-oauthlib.readthedocs.io/en/latest/examples/real_world_example.html#real-example) to a file called webapp.py
  * Some customizations:
    * Have it “import json”
    * Have it read in creds.json
    fileObject = open("creds.json", "r")  
    jsoncontent = fileObject.read()  
    creds = json.loads(jsoncontent)   
    * Change variables to use values from json file. E.g:
    * client_id = creds['client_id']
    * Change last block to use SSL
    if __name__ == "__main__":  
    #This allows us to use a plain HTTP callback  
    os.environ['OAUTHLIB_INSECURE_TRANSPORT'] = "1"  
    app.secret_key = os.urandom(24)  
    #app.run(debug=True)  
    app.run(ssl_context="adhoc")  

* Create and use virtual environment
     * `python3 -m venv venv`
     * `source venv/bin/activate`
  * Install wheel using pip
     * `pip3 install wheel`
  * Install requirements
     * `pip3 install Flask`
     * `pip3 install pyOpenSSL`
     * `pip3 install requests_oathlib`
  * Run the app:
     * `python3 webapp.py`
  * Open local Firefox and browse to https://127.0.0.1:5000/
     * json content should now be on your GitHub profile



