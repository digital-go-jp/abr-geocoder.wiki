```
git clone git@github.com:digital-go-jp/abr-geocoder.git
cd abr-geocoder
git checkout v2-beta
npm install
npm run build
node build/cli/cli.js download # v1とDB構造が違うので注意
echo "東京都千代田区紀尾井町1-3" | node build/cli/cli.js
```