1. Ensure you're logged on npm with `$ npm login`; [create an account](https://www.npmjs.com/signup) if you don't have one yet;
1. Ensure tests are green: `$ npm run test`;
1. Ensure code lint is okay: `$ npm run lint`;
1. Ensure the playground is okay: `$ npm start` then open http://localhost:8080/ and toy around with the forms;
1. Bump version in `package.json` (don't forget to remove any trailing `-dev` suffix);
1. `$ git commit -a -m"Bump vX.X.X."`;
1. `$ git push`;
1. `$ git tag vX.X.X`;
1. `$ git push origin vX.X.X`;
1. `$ npm run publish-to-npm`;
1. Check CDN url is OK: https://npmcdn.com/react-jsonschema-form/dist/react-jsonschema-form.js;
1. `$ npm run publish-to-gh-pages`;
1. Check demo is okay: http://mozilla-services.github.io/react-jsonschema-form/;
1. Create a new release at https://github.com/mozilla-services/react-jsonschema-form/releases;
1. Update the `package.json` living in the *master* branch with the version suffixed with `-dev`; 
1. Done.
