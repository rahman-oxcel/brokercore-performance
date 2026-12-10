# BrokerCore performance report

**https://rahman-oxcel.github.io/brokercore-performance/**

The page is AES-256 encrypted ([StatiCrypt](https://github.com/robinmoisson/staticrypt)).
Ask Rahman for the password. This repo is public, so only the encrypted output ships;
the source stays local in `src/` (git-ignored).

## Rebuilding

The report itself is built in `C:\Claude\live-testing\performance-page` (`node build.js <update file> <previous snapshot>`).
Copy its `index.html` to `src/report.html`, then:

```
npx staticrypt src/report.html -p "<password>" -d build --short --remember 30 --template-title "BrokerCore performance report" --template-instructions "Enter the password to open the report." --template-placeholder "Password" --template-button "Open the report" --template-remember "Remember me on this device for 30 days" --template-error "That password did not work." --template-color-primary "#0DA5F6" --template-color-secondary "#F5F6F8"
cp build/report.html index.html
```

Keep `.staticrypt.json` (the salt) so a rebuild with the same password keeps "remember me" working.
Never commit the plain page.
