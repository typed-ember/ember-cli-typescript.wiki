# Introduction

The tsconfig.json file has two consumers: broccoli pipeline and IDEs. To get proper support in VS Code and Atom you may need to edit the configuration file. Below are some examples that work for other people. Where you see `<app name>`, substitute the name of your application (as specified in your `package.json` file and used for all "absolute" imports in your app).

```json
{
  "compilerOptions": {
    "target": "ES6",
    "allowJs": true,
    "moduleResolution": "node",
    "noEmitOnError": true,
    "noEmit": true,
    "baseUrl": ".",
    "paths": {
      "<app name>/config/*": ["config/*"],
      "<app name>/tests/*": ["tests/*"],
      "<app name>/*": ["app/*"],
      "npm:*": ["local-types/*", "node_modules/@types/*"],
      "*": ["local-types/*", "node_modules/@types/*"]
    }
  },
  "include": [
    "app/**/*",
    "tests/**/*"
  ]
}
```