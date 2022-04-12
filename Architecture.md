## Back-end
Our back-end primarily utilizes AWS. This includes:
* [AWS DynamoDB](https://aws.amazon.com/dynamodb/) for data storage
* [AWS AppSync](https://aws.amazon.com/appsync/) for middleware

## Front-end
The front-end is made using [React Native](https://reactnative.dev/). 
Various npm packages are used alongside React Native, including:
* [Redux](https://redux.js.org/) for global state managing
* [React navigation](https://reactnavigation.org/) for app navigation
* [React Native SVG](https://github.com/react-native-svg/react-native-svg) for rendering SVGs, like the participants icons
* [AWS Amplify](https://www.npmjs.com/package/aws-amplify-react-native) for interacting with AWS services

## Querying SkipTheDishes
Restaurants are pulled from SkipTheDishes by querying `https://api.skipthedishes.com/customer/v1/graphql` and then parsing the data. More information can be found in the [SkipTheDishes.js](https://github.com/DecidrApp/decidr/blob/master/src/apis/SkipTheDishes.js) script.