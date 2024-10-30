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


