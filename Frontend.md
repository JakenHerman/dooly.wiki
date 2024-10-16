Dooly uses a Tauri front-end.

## Tauri
To run the Tauri application, you'll need to `cd dooly-gui && yarn` followed by `yarn tauri dev`. Make sure your rocket server is up and running.

## Styles
Dooly uses Tailwind CSS. Add tailwind directives to `dooly-gui/src/App.css` (as an example):

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

To run the Tailwind build process, run:

```
npx tailwindcss -i ./src/App.css -o ./src/output.css --watch
```