## Website/App

`feedmejefferson.com` is a [SPA (single page app)](https://en.wikipedia.org/wiki/Single-page_application) built in angular and hosted on Google's Firebase hosting service. 

The diagram below illustrates a number of components that make up the `feedmejefferson` app and how they work together. 

[[images/feedme-architecture-diagram.png]]

## Firebase

Firebase is essentially a slimmed down facade to Google's more extensive GCP (Google Cloud Platform). Currently we are using the _spark_ free tier.

### Hosting

The static html, css and javascript web components that make up the site are hosted with firebase. We don't currently have any automated CI/CD build server, instead the app is checked out from the [feedme-ng](https://github.com/feedmejefferson/feedme-ng) github repo, built locally on our main developer's laptop and deployed from there (this is an obvious area for improvement). 

### Cloud Storage

While the current functionality of the app could be provided completely with static hosting, we use Google's _Cloud Storage_ for hosting our static _assets_ (food images, metadata and model data) to separate the deployment of new images and model changes from the process of developing, building and deploying the app itself.   

The [spatula](https://github.com/feedmejefferson/spatula) repo includes some of the code/logic used to scrape public domain and creative commons labeled images (along with their attribution and tag list metadata) from source websites. 

### Cloud Functions

Since `feedmejefferson` is a Single Page Application hosted on a third party's static hosting service, we don't have any web logs to analyze. When a user selects one image over another, new images are downloaded, but the URL that the user sees in the browser bar is never actually sent to a server, it is resolved by javascript in the user's browser and individual resources are requested from the server as needed. With caching, even the hosting service might not see if the same image is displayed twice. This means that we have no way of knowing which images a user has selected as they navigate a food space. 

The only way to get user appetite preferences is to actively send them to a logging service. Firebase supports _serverless lambda functions_ written in javascript -- functions that get loaded on demand when a URL is called. We use one of these functions to log appetite sessions in batches. When the user has clicked on a number of food images as part of a single appetite session, and provided the user has opted in to sending us their anonymous appetite data, we batch up all of those choices and send them behind the scenes as a single request to a url which logs that data on our server.

The logic for this logging service is minimal and located in the [appetite](https://github.com/feedmejefferson/appetite) repo.

## Data