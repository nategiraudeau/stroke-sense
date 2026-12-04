# Website

The website is a static Vercel app. It uses the AWS API for jobs and reports
and Cognito for Google sign-in.

## Test the site on your computer

From `website-aws-dev/`, start the tests. Build the site. Then start the local web server.

```sh
npm test
npm run build
python -m http.server 8000 --directory dist
```

Open [the local site](http://127.0.0.1:8000/demos/).
Use an approved AWS endpoint for API tests.

## Configure Vercel

Set the root directory to `website-aws-dev`. Set the build command to
`npm run build`. Set the output directory to `dist`.

| Variable | Value |
| --- | --- |
| `STROKESENSE_AWS_API_URL` | AWS API URL |
| `STROKESENSE_COGNITO_DOMAIN` | Cognito login URL |
| `STROKESENSE_COGNITO_CLIENT_ID` | Public Cognito client ID |
| `STROKESENSE_ENABLE_CPU_ANALYSIS` | Keep `false` until you check the AWS worker and account limits |
| `STROKESENSE_ENABLE_DEEP_ANALYSIS` | Keep `false` |

**CAUTION:** Keep secrets out of these variables. The build writes public
configuration to `dist/assets/aws-config.js`.

In Cognito, set the callback to the full `/demos/` URL of the website.
In Google OAuth, set the redirect to the Cognito `/oauth2/idpresponse` URL.
See [AWS deployment](../infra/aws/README.md) for the AWS configuration.
