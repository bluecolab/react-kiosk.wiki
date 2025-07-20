## Frontend Technical Overview

### Tech Stack

The tech stack is list of all the languages, frameworks, UI components etc. we use. Hover the &#9432; to learn more. The specific versions of each software (if needed) are listed in the package.json.

- Languages
  - [TypeScript](https://www.typescriptlang.org/)
- Library <abbr title="Libraries are pre-written code that helps you create apps. In this case the main library we use for this app is React.">&#9432;</abbr>
  - [React](https://react.dev) <abbr title="React is the library used to help create the interactive and responsive UIs. It splits the App into components (parts) and if data changes or user interacts it is able to efficiently update them.">&#9432;</abbr>
- Framework + UI Components <abbr title="A framework provides additional tools, APIs, and libraries to make development easier.">&#9432;</abbr> - [React Native](https://reactnative.dev/) <abbr title="React Native builds on top of React. Instead of making components browser based, it instead converts them to components that are native to your phone. By itself it's still bare bones.
  ">&#9432;</abbr> - [Expo](https://expo.dev/) <abbr title="Expo builds on top of React Native and handles all of the setup and configuration normally required. It also provides the ability to get camera or location in a much easier fashion.It also provides helpful tools lke the Expo Go app or Expo EAS services which help make development easier.">&#9432;</abbr>
- Visualizations <abbr title="We need visualizations for the graphically displaying water data.
  ">&#9432;</abbr> - [Victory Native](https://commerce.nearform.com/open-source/victory-native/) <abbr title="Victory (Victory-Native) is used to create the line and gauge chart.   
  ">&#9432;</abbr>
- Styling <abbr title="Styling helps control how the app looks, make it visually appealing.
  ">&#9432;</abbr> - [Tailwind](https://tailwindcss.com/docs/installation/using-vite) + [Nativewind](https://www.nativewind.dev/) <abbr title="Tailwind is a way of creating inline styling. Helps condense the amount of CSS you would need to write. Nativewind is the version of Tailwind built for React Native apps.">&#9432;</abbr>
- Routing <abbr title="How users navigate the app.">&#9432;</abbr>
  - [Expo Router](https://docs.expo.dev/router/introduction/) <abbr title="Enables file-based navigation.">&#9432;</abbr>
- API Requests
  - [Axios](https://axios-http.com/) <abbr title="Axios is a library used to make the API requests.">&#9432;</abbr>
- Date Handler <abbr title="We use third-party libraries as the built in Date object has quirks and limitations.">&#9432;</abbr>
  - [Luxon](https://moment.github.io/luxon/#/) <abbr title="Luxon is our way of managing time.">&#9432;</abbr>
- Local Previewing
  - [Expo CLI](https://docs.expo.dev/more/expo-cli/) <abbr title="Expo provides many tools to help with testing and previewing.">&#9432;</abbr>
- Bundler <abbr title="A bundler is used during the build process. It combines all the JavaScript, assets, and dependencies into one big file.">&#9432;</abbr>
  - [Metro](https://metrobundler.dev/) <abbr title="Metro is a bundler that was built for React Native apps. Some configuration, such as those for Nativewind can be found on metro.config.js.">&#9432;</abbr>
- Compiler <abbr title="A compiler converts any newer JavaScript syntax into JavaScript that's supported by React Native. 
  ">&#9432;</abbr> - [Babel](https://babeljs.io/) <abbr title="Babel is the compiler used for React Native/Expo apps. Some configurations, such as plugins may be specified here.
  ">&#9432;</abbr>
- Build <abbr title="Converts JavaScript to code runnable by device.">&#9432;</abbr>
  - [Expo EAS](https://expo.dev/eas) <abbr title="Expo provides a free service to build apps.">&#9432;</abbr>
- Linting <abbr title="Linting is a form of static code analysis, checking the code for potential errors without actually running it.">&#9432;</abbr>
  - [ESLint](https://eslint.org/) <abbr title="We use ESLint as our linter for the project. Generally make sure there are no errors. Warning are not ideal but can be kept.">&#9432;</abbr>

### File structure

We use [file-based navigation](https://docs.expo.dev/router/basics/core-concepts/) provided via the [Expo Router](https://docs.expo.dev/router/introduction/) for navigation.

Please follow this structure when creating new files:

```
aquawatch_mobile_app - Parent folder, for all sob-directories and config files
├───app - For all app pages and navigation related files
│   └───(tabs) - Our main navigation pattern, all pages should be under this directory
├───assets - For all images, icons, and fonts
├───components - For all of the custom components (building blocks of pages)
├───contexts - For all of the custom contexts (a way to share data between all pages and components)
├───hooks - For all of the custom hooks (reusable logic for state, data fetching, etc.)
├───patches - For patches needed to fix broken npm packages
└───types - For all custom TypeScript type definitions
```

Each of the above directories may be organized even further, grouped by similar functionality.
