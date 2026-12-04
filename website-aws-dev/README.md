# Website

The website is a static Vercel app. It uses the AWS API for jobs and reports
and Cognito for Google sign-in.

## Test the site on your computer

From `website-aws-dev/`, start the tests. Build the site. Then start the local web server.

```sh
npm test
npm run build
python -m http.server 8000 --bind 127.0.0.1 --directory dist
```

Open [the local site](http://127.0.0.1:8000/demos/).
Use the local server to check static pages. For an API test, set the website
variables before the build. Use an approved AWS endpoint.

## Configure Vercel

Set the root directory to `website-aws-dev`. Set the build command to
`npm run build`. Set the output directory to `dist`.

| Variable | Value |
| --- | --- |
| `STROKESENSE_AWS_API_URL` | AWS API URL |
| `STROKESENSE_COGNITO_DOMAIN` | Cognito login URL |
| `STROKESENSE_COGNITO_CLIENT_ID` | Public Cognito client ID |
| `STROKESENSE_ENABLE_CPU_ANALYSIS` | Keep `false` until you check the AWS worker and account limits |

**CAUTION:** Keep secrets out of these variables. The build writes public
configuration to `dist/assets/aws-config.js`.

Set the approved CORS origin and Cognito callback URL for each test website.
Use the [AWS configuration](../infra/aws/README.md#connect-the-website) for the callback
and Google OAuth redirect.

The public demo uses the `/guest-sample/` rewrite in
[`vercel.json`](vercel.json). The local Python server does not apply this rewrite.
Check the destination URL before you deploy a test website.
