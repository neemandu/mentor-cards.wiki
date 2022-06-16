## Error: node_modules/amazon-cognito-identity-js/index.d.ts:1:1 - error TS6200: Definitions of the following identifiers conflict with those in another file: ClientMetadata, AuthenticationDetails, CognitoUser, CognitoUserAttribute, CognitoUserPool, CognitoUserSession, CognitoAccessToken, CognitoIdToken, CognitoRefreshToken, CookieStorage, UserAgent, appendToCognitoUserAgent

## FIX:
delete package-lock.json
delete node_modules
npm install aws-amplify@latest
npm install aws-amplify@3.3.14
npm install @aws-amplify/ui-angular@0.4.17

[https://github.com/aws-amplify/amplify-js/issues/7986](https://github.com/aws-amplify/amplify-js/issues/7986)