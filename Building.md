You can build rayous's pages into normal htmls in your `public` folder if they're not a dynamic route, you can also include your static files if you want.
```bash
npx rayous build / /home /posts
```

You can also build all pages with this:
```bash
npx rayous build "*"
```

You can include your static files from the `static` folder like this:
```bash
npx rayous build static
```

To make a complete build, you can:
```bash
npx rayous build "*" static
```