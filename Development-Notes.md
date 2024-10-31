10/30/2024

Let's just try to get an example data pull going to make sure that using teller.io will work for our usecases. I'm going to follow the instructions on the quickstart guide: https://teller.io/docs/guides/quickstart

Per the intro, `Grab your application id from the [Application Settings](https://teller.io/settings/application) page on the Dashboard. Your application id is how Teller Connect identifies which application it will be enrolling accounts for.`
I have my application ID and I have created a new application certificate. The certificate and private key are now on my computer.

I've attempted the sandbox example in the quickstart guide: 

`# Clone into the examples repo`
`git clone https://github.com/tellerhq/examples.git`
`cd examples/python`

`# Run the example application`
`make run app_id=YOUR_APP_ID env=sandbox cert=/path/to/cert.pem key=/path/to/private-key.pem`


Received the error message: `make: *** No rule to make target 'run'.  Stop.`

Created a venv and pip installed items in requirements.txt. Try again. Same issue.

The python directory readme has a slightly different bash command. Let's try that instead. 
`$ python3 teller.py --environment development --cert /path/to/cert.pem --cert-key /path/to/key.pem`

Sweet! Now listening in on expected port.
Okay - lots of troubleshooting. Here's what ended up working:

Set up the frontend - modify index.js by inputting the application id and the environment.

Run `./static.sh` and it'll spin up an http server on port 8000.

Navigate to `localhost:8000` and it'll pop up the demo frontend.

Connected to chase. it worked! Was able to see all of my transactions and stuff. It was cool.

Next steps:
- Try to connect all accounts through development environment through Teller.
- Understand the output of the api call to see what all I can do with a teller call
- Understand what needs to be done with backend and whether it can be written all in python
- Understand what needs to be done with frontend and what language I should use for it
- Determine what the frontend/backend architecture is going to look like - Do I need to set up an http server for this?


