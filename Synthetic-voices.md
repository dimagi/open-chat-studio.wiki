Only [AWS Polly](https://aws.amazon.com/polly/) is currently supported.

Please note: Voices with an asterix (*) indicates [neual voices](https://docs.aws.amazon.com/polly/latest/dg/NTTS-main.html). These are a bit more expensive to use, but sound more human-like.

To set up a synthetic voice for your bot, you'll need to configure the following environment variables:

```Shell
AWS_POLLY_ACCESS_KEY_ID
AWS_POLLY_SECRET_KEY
AWS_POLLY_REGION
```