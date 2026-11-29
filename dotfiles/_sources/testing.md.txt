# Testing

The shell setup is tested by running it inside the Docker image and driving it with [shell-tester](https://docs.dt.in.th/shell-tester/index.html).

Install dependencies:

```sh
yarn --cwd=example-updater
```

Run all tests:

```sh
node example-updater/test
```

Run a specific test:

```sh
node example-updater/test basic
```
