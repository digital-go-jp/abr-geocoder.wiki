# インストール方法

```
git clone git@github.com:digital-go-jp/abr-geocoder.git
cd abr-geocoder
git checkout v2-beta
npm install
npm run build
node build/cli/cli.js download # v1とDB構造が違うので注意
echo "東京都千代田区紀尾井町1-3" | node build/cli/cli.js
```

# 仕様
![v2-beta](https://github.com/digital-go-jp/abr-geocoder/assets/103909883/1bbf7f83-1360-4d27-b8cb-166655273c9b)
