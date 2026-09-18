## Frontend Technical Overview

### Tech Stack

The tech stack is list of all the languages, frameworks, UI components etc. we use. Hover the &#9432; to learn more. The specific versions of each software (if needed) are listed in the package.json.

- Languages
  - [TypeScript](https://www.typescriptlang.org/)
- Library <abbr title="Libraries are pre-written code that helps you create apps. In this case the main library we use for this app is React.">&#9432;</abbr>
  - [React](https://react.dev) <abbr title="React is the library used to help create the interactive and responsive UIs. It splits the App into components (parts) and if data changes or user interacts it is able to efficiently update them.">&#9432;</abbr>
- Framework + UI Components <abbr title="A framework provides additional tools, APIs, and libraries to make development easier.">&#9432;</abbr> 
    - [React Native](https://reactnative.dev/) <abbr title="React Native builds on top of React. Instead of making components browser based, it instead converts them to components that are native to your phone. By itself it's still bare bones.
  ">&#9432;</abbr> 
    - [Expo](https://expo.dev/) <abbr title="Expo builds on top of React Native and handles all of the setup and configuration normally required. It also provides the ability to get camera or location in a much easier fashion.It also provides helpful tools lke the Expo Go app or Expo EAS services which help make development easier.">&#9432;</abbr>
  ">&#9432;</abbr>
- Styling <abbr title="Styling helps control how the app looks, make it visually appealing.
  ">&#9432;</abbr> 
    - [Tailwind](https://tailwindcss.com/docs/installation/using-vite) + [Nativewind](https://www.nativewind.dev/) <abbr title="Tailwind is a way of creating inline styling. Helps condense the amount of CSS you would need to write. Nativewind is the version of Tailwind built for React Native apps.">&#9432;</abbr>
- Routing <abbr title="How users navigate the app.">&#9432;</abbr>- Routing <abbr title="How users navigate the app.">&#9432;</abbr>
  - [Expo Router](https://docs.expo.dev/router/introduction/) <abbr title="Enables file-based navigation.">&#9432;</abbr>
- Local Previewing
  - [Expo CLI](https://docs.expo.dev/more/expo-cli/) <abbr title="Expo provides many tools to help with testing and previewing.">&#9432;</abbr>
  <!-- - Bundler <abbr title="A bundler is used during the build process. It combines all the JavaScript, assets, and dependencies into one big file.">&#9432;</abbr>
  - [Metro](https://metrobundler.dev/) <abbr title="Metro is a bundler that was built for React Native apps. Some configuration, such as those for Nativewind can be found on metro.config.js.">&#9432;</abbr>
- Compiler <abbr title="A compiler converts any newer JavaScript syntax into JavaScript that's supported by React Native. 
  ">&#9432;</abbr> - [Babel](https://babeljs.io/) <abbr title="Babel is the compiler used for React Native/Expo apps. Some configurations, such as plugins may be specified here.
  ">&#9432;</abbr> -->
- Build <abbr title="Converts JavaScript to code runnable by browsers.">&#9432;</abbr>
  - [GitHub Actions](https://github.com/features/actions) <abbr title="Automated scripts to build the kiosk.">&#9432;</abbr>
- Linting <abbr title="Linting is a form of static code analysis, checking the code for potential errors without actually running it.">&#9432;</abbr>
  - [ESLint](https://eslint.org/) <abbr title="We use ESLint as our linter for the project.">&#9432;</abbr>
  - [Prettier](https://Prettier.io/) <abbr title="We use Prettier as our formatter.">&#9432;</abbr>

### File structure

We use [file-based navigation](https://docs.expo.dev/router/basics/core-concepts/) provided via the [Expo Router](https://docs.expo.dev/router/introduction/) for navigation.

Please follow this structure when creating new files:

```
react-kiosk - Parent folder, for all sob-directories and config files
├───.github - The files for workflows for GitHub Actions and the pull request template.
├───.vscode -  The files to configure VS Code setting such that all developers share common settings
├───app - For all app pages and navigation related files
├───assets - For all images, icons, and fonts
├───components - For all of the custom components (building blocks of pages)
├───hooks - For all of the custom hooks (reusable logic for state, data fetching, etc.)
└───types - For all custom TypeScript type definitions
```

Each of the above directories may be organized even further, grouped by similar functionality.
