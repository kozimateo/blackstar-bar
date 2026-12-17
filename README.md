# Black Star · Bar

Position a floating control and inspect how its bounds change as you resize the viewport.

![Running Black Star · Bar interface](docs/interface.webp)

## Run locally

Use Python 3.12. Only the Python standard library is needed.

```sh
python run.py
```

Open [127.0.0.1:8090](http://127.0.0.1:8090/). Stop the server with Ctrl+C before starting another tool on this port. Keep the server on loopback.

## Using Bar

Move either slider, open the bar, then shrink the browser window. Press **Escape** to collapse it. Import `placeBar` from `public/index.mjs` for use in another interface.

## Data and limitations

The anchor is constrained to the browser viewport. The study does not place an overlay on the operating system.

## Browser check

Open the floating control and verify that its bounds are visible. To run the included check, install the test dependencies in a clean environment after the steps above and stop the app first.

```sh
python -m pip install playwright
python -m playwright install chromium
python test_browser.py
```

[Black Star suite](https://github.com/kozimateo/blackstar) · [AGPL-3.0](LICENSE)
