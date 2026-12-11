```js filename="ProfilePageContext.js|jsx" renderer="react" language="js"
import { createContext } from 'react';

import { UserPostsContainer } from './UserPostsContainer';
import { UserFriendsContainer } from './UserFriendsContainer';

//👇 Used when no provider is above the component, such as in your application
const ProfilePageContext = createContext({
  UserPostsContainer,
  UserFriendsContainer,
});

export default ProfilePageContext;
```

```js filename="ProfilePageContext.js|jsx" renderer="solid" language="js"
import { createContext } from 'solid-js';

import { UserPostsContainer } from './UserPostsContainer';
import { UserFriendsContainer } from './UserFriendsContainer';

//👇 Used when no provider is above the component, such as in your application
const ProfilePageContext = createContext({
  UserPostsContainer,
  UserFriendsContainer,
});

export default ProfilePageContext;
```
