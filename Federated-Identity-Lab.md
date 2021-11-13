# Issues

One of the biggest issues I had with this lab is that I have not used json files much.  I have moved them around in things like ELK stacks but have not really written them much myself.  The issue I ran into was that I forgot the comma at the end of a few of the lines and when I went to run the app.py file, it failed and I spent a decent amount of time trying to figure out what was going on.

# Setting up oauth

reference app.py and requirements.txt in the code section

commands needed:

`sudo apt update`

`sudo apt install -y build-essential python3-pip libffi-dev python3-setuptools libssl-dev`

`sudo apt install python3.8-venv`

`mkdir oauth-lab`

`cd oauth-lab`

`python3 -m venv venv`

`source venv/bin/activate`

`pip3 install wheel`

`pip3 install -r requirements.txt`

`python app.py`

![](https://user-images.githubusercontent.com/54775517/141658492-93748f86-d103-4b4c-b60b-e5dc73c0d38e.png)

I logged in before taking the screen shot so I could not get the exact one asked for.

![](https://user-images.githubusercontent.com/54775517/141658541-2312539b-8a97-4841-896c-b5dd65b3214d.png)

I found my username and password in the request perameters.

![](https://user-images.githubusercontent.com/54775517/141658880-2daa7132-4404-467a-b576-69e617cc9073.png)

![](https://user-images.githubusercontent.com/54775517/141658891-455e5b21-144b-4821-af4d-a133eec6f23e.png)

![](https://user-images.githubusercontent.com/54775517/141658999-fd9364e7-c141-4f4a-bce7-ed0dd4975aba.png)

![](https://user-images.githubusercontent.com/54775517/141660830-e1473e29-57ca-444a-90a1-34b305a8e655.png)