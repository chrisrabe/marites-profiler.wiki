Welcome to the Marites Profiler Wiki!

- [About](#about)
- [Getting started](#getting-started)
- [Architecture](#architecture)

## <a name="about"></a>About

### The team

- [Chris Rabe](https://www.linkedin.com/in/chrisrabe1/)

### What is personalisation?

Personalisation refers to the process of businesses or websites tailoring their offerings based on a user's preference. [It is proven to provide many benefits](https://blog.useproof.com/9-benefits-of-website-personalization) for businesses and their customers. It can result in better conversions, improved customer loyalty, better user experience, increased sales, and higher retention. 

Most businesses approach personalisation in two ways; historical based personalisation and session based personalisation. 

Historical based personalisation is when applications analyse the user's activity since their account was created to provide tailored recommendations. The more the user uses the application, the better the recommendations get. Music recommendations by Spotify is an example of this.

Session based personalisation is when applications provide recommendations based on the user's activity in their current session. For example, whenever you're browsing items in Amazon, the website slowly starts recommending items that are based on what you've recently searched.

Businesses generally use a combination of both to reap its benefits. Personalisation is generally applied to businesses which involves some form of advertising on their content or products. Examples of this are news websites, social media websites, blogs or e-commerce applications.

### The problem
_Personalisation take long when users don't spend enough time using the application._ At the time of writing this, I currently work as a full stack engineer in a global travel industry company. During my time working there, I learnt that timing is an extremely important factor to generating sales. We need to be able to present the right content at the right time to attract user interest.

We recently released a new feature which allows users to register for our site to receive travel recommendations and rewards. Our current recommendations are based on marketers' research. This currently generates sales but adding a personalisation capability may theoretically yield better results.

### The solution
In this hackathon, I tried to explore whether it's possible to personalise a user's experience **as soon as they create their account**. Most companies generally address this by asking the user a long-winded questionnaire. I wanted to make sure that users also do not have to go through that process.

At the time of writing this, [Amazon released a new feature for Amazon Comprehend called Targeted Sentimental Analysis](https://aws.amazon.com/blogs/machine-learning/extract-granular-sentiment-in-text-with-amazon-comprehend-targeted-sentiment/) last month. This feature uses NLP to extract key terms from a piece of text and the user's sentiment towards those terms.

My solution (the Marites Profiler) would use this new feature to determine the user's overall interest by analysing their Twitter posts and the posts of their followers. This data is placed into Tigergraph so that I can retrieve the relationships between users and interests in an efficient manner.

## <a name="getting-started"></a>Getting Started

### Pre-requisites
- [Python 3 and Pip](https://www.python.org/downloads/)
- [NodeJS and AWS](https://nodejs.org/en/download/)
- [Created a free-tier Tigergraph solution](https://docs.tigergraph.com/cloud/start/overview)
- [Amazon account with AdminAccess permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html)
- [Installed AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- [Installed AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/getting_started.html)
- [Installed Docker Desktop](https://docs.docker.com/desktop/)
- [Registered for Twitter API access and generated API key](https://developer.twitter.com/en/docs/twitter-api)

#### Optional
_You need these if you want to keep your free-tier solution alive forever._

- [Heroku account](https://signup.heroku.com/)
- [Installed Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)

### Instructions

#### Step 1: Set up your graph schema


#### Step 2: Setting up AWS infrastructure

1. Go into the `marites-cdk` folder
2. Create a `.env` file with the following contents
```
BEARER_TOKEN=AAAAAAAAAAAAAAAAAAAAADItbAEAAAAA47lEuRMvsGtSyR7HTviSAj3qKHI%3DosDHilxRzMSOXUEMCvwWhrn7Z2d2o7T371h4i0jc5WuyZiawru
DATA_ACCESS_ROLE=arn:aws:iam::368767127050:role/Role-Comprehend-DataAccess
TG_HOST=XXX
TG_PASSWORD=XXXX
TG_SECRET=XXXXX
```

## <a name="architecture"></a>Architecture
