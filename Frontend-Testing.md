For help installing use: https://docs.cypress.io/guides/getting-started/installing-cypress.html#System-requirements

1. go to `./Tradespace/tradespaceui` in bash.

2. Type in `npm install cypress --save-dev`

3. Type in `npx cypress open`

4. This will open the GUI program to visualize the tests.

5. Test the file in `./cypress/integration/home.spec.js`

6. Enjoy!

https://www.youtube.com/watch?v=XD609s7hQM4&feature=youtu.be&fbclid=IwAR2cUvBhPcyewB8On59dZKyjE1bfR8VYfFgX5fQ36xea0K3TwC1XmPqQBvQ

Features the frontend Cypress test tests for:

Search: Look for an item in the search bar and make sure that it's a relevant item.

Check if item components exist: Look for an item and make sure the item UI looks exactly as expected.

Edit Items: Go to the items page in the Account tab, look for an item and edit its descriptions and see if the description has been changed.

Trade Transaction: Find an item and start trade with the item and make sure the item shows up in the Account's trade page.

Edit Profile: Go to the profile page in my Account and change my name and see if my name has been changed. 
