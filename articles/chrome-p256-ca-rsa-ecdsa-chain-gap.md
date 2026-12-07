---
title: "ChromeのP-256 CA不信任に備える｜RSAとECDSAの2枚持ちで見落とす中間CA"
emoji: "🔐"
type: "tech"
topics: ["chrome", "tls", "openssl", "security", "https"]
published: false
publish_date: 2026-12-08
---

HTTPS サイトを運用し、Chrome の方針変更に向けてどの証明書を調べるか決めたい方に向けた記事です。RSA と ECDSA（どちらも公開鍵署名に使う方式）の証明書を併用するサイトでは、RSA 側だけを見ると、ECDSA 側の中間 CA の鍵を見落とします。中間 CA は、信頼の起点とサイトの証明書をつなぐ認証局です。そこで、接続条件を変えて、検証に使われた CA（証明書を発行する認証局）の公開鍵を調べます。手元の検証経路は Chrome が組む経路と異なる場合があります。

## 発表のどこまでを点検の前提にするか

接続ごとに CA の鍵を見る方針は、発表で不信任の対象がどこに置かれているかに基づきます。Chrome Security Team の「Keeping HTTPS Connections Safe in Chrome」（2026-12-03 公開）は、ECDSA の P-256（楕円曲線の名前で、secp256r1 とも呼ばれます）を使う CA の鍵について、2027年3月15日から信頼しなくなる予定を示しています。発表の動詞は intends です。対象の CA につながるサイトでは、全画面の警告（interstitial）が表示される想定です。

一方、リーフ（サーバー自身の証明書）の P-256 鍵については、移行が強く推奨されています。不信任の対象として発表に挙がっているのは CA の鍵です。この区別があるので、リーフに P-256 と出た時点で置き換えが必要と判断することはできません。

## 検証に使われた CA の公開鍵を追います

リーフの鍵と CA の鍵を区別すると、確認する範囲はサイトから信頼の起点までの検証経路のうち、CA が占める部分になります。中間 CA に加えて、ルート CA（信頼の起点となる認証局）の公開鍵も調べます。ルートの鍵が P-384（P-256 とは別の楕円曲線）でも、その手前の中間 CA が P-256 なら該当します。

クロス署名は、ある CA の証明書を別の CA が署名することです。発表では経路ごとの扱いまで区別していないため、クロス署名版が検証に使われれば、その公開鍵も確認します。サーバーが送った証明書で検証経路に入らなかったものは、送付分として確認します。見る欄は証明書に含まれる公開鍵です。たとえば `ecdsa-with-SHA256` は署名方式なので、その表示だけでは CA の公開鍵が P-256 かどうかは分かりません。

## Cloudflare では接続条件で中間 CA が変わりました

検証経路の CA を対象にしても、接続が一通りだけなら、別の証明書から始まる経路が点検から漏れます。2026年12月7日の `www.cloudflare.com` の確認では、既定の接続と RSA を指定した接続で、サーバーが送る中間 CA が変わりました。既定の接続で送付内容を見るには、次のように実行します。

```bash
H=www.cloudflare.com
openssl s_client -connect "$H:443" -servername "$H" -showcerts </dev/null 2>/dev/null | openssl crl2pkcs7 -nocrl -certfile /dev/stdin | openssl pkcs7 -print_certs -text -noout | grep -E "Subject:|ASN1 OID:|Public-Key:"
```

既定の接続では、証明書の名義を示す `Subject` に WE1 が現れます。その公開鍵欄は `ASN1 OID: prime256v1` で、P-256 を示します。RSA を指定した接続では WR1 に変わり、鍵は RSA 2048 でした。

TLS は HTTPS の通信を保護するプロトコルです。手元で検証した経路でも、`www.google.com` は既定の接続で WE2、TLS 1.2 で RSA を指定すると WR2 になりました。`github.com` は同じ条件の違いで Sectigo DV E36 から DV R36 に変わりました。この3サイトでは、既定の接続では中間 CA に P-256 があり、RSA 側の経路には該当する CA 鍵がありませんでした。

## 発行元別の実測から何を判断できるか

接続条件で中間 CA が変わる以上、発行元の名前だけで対象かどうかを決めることはできません。次の表は2026年12月7日に、macOS、Python 3.15.2、OpenSSL 4.1.0 を使い、既定の TLS 1.3 接続から手元の信頼ストアで組んだ経路を整理したものです。信頼ストアは、検証時に信頼の起点として使う証明書の集まりです。この確認では Homebrew の OpenSSL の `cert.pem` を使いました。Amazon の2行は試し用サイトです。

| 観測した接続先 | 検証経路に入った主な CA 鍵 | P-256 が該当した位置 |
| --- | --- | --- |
| `codequest.work` | Let’s Encrypt YR2（RSA 2048）、Root YR → ISRG Root X1（いずれも RSA 4096） | なし |
| `seo.codequest.work` | Let’s Encrypt YE1、Root YE → ISRG Root X2（いずれも P-384） | なし |
| `www.google.com` | Google Trust Services WE2（P-256）、GTS Root R4（P-384） | 中間 |
| `www.cloudflare.com` | Google Trust Services WE1（P-256）、GTS Root R4（P-384） | 中間 |
| `github.com` | Sectigo DV E36（P-256）、Root E46（P-384） | 中間 |
| `valid.rootca3.demo.amazontrust.com` | Amazon ECDSA 256 M01、Amazon Root CA 3（ともに P-256） | 中間とルート |
| `valid.rootca4.demo.amazontrust.com` | Amazon ECDSA 384 M04、Amazon Root CA 4（ともに P-384） | なし |

Let’s Encrypt の ECDSA の例では CA の鍵が P-384 でそろい、Google Trust Services と Sectigo の例ではルートが P-384 でも中間 CA が該当しました。この表が示すのは当日の接続条件で得た結果です。Chrome が RSA と ECDSA のどちらの証明書を受け取るかは測っていません。

## 手元の結果を置き換えの判断に使います

実測が示す範囲を押さえたら、手元の点検結果を基に、該当する証明書の管理先をたどります。Chrome は Chrome Root Store（Chrome の信頼ストア）を使います。両方の接続を点検した3サイトでは、サーバーが送った GTS Root R4 または Sectigo Root E46 のクロス署名版に代わり、自己署名のルートが経路に入りました。送付内容、手元で組んだ経路、Chrome で組まれる経路は、それぞれ確認の範囲が違います。

- 2枚持ちで ECDSA 側だけが該当したら、その側を置き換え、導入後に両方の接続を点検します。
- CA から直接取っている場合は、予定日より前に、P-256 を使わない CA が発行する置き換え証明書について発行元と調整します。
- ホスティング事業者や CDN（コンテンツ配信網）の管理下なら、事業者と置き換えを進めます。証明書を選べない場合は事業者の案内を確認します。
- AWS Certificate Manager（ACM、AWS の証明書管理サービス）では、実際に使う証明書の経路を調べます。公開証明書で RSA_2048 や EC_secp384r1 を選べますが、試し用サイトと同じ経路になるかは、ACM で発行した証明書では確認していません。
- Let’s Encrypt の測定では、RSA 側にも ECDSA 側にも該当する CA 鍵はありませんでした。運用中のドメインでも経路を確認します。

## うまくいかないとき

置き換えの要否を決めるには、まず接続と証明書の検証が通る必要があります。試験用サーバーが中間 CA を送らなかったときは、手元で経路を作れず、点検スクリプトは終了コード 2 を返しました。終了コードはコマンドが処理結果を伝える数値です。同じように検証が止まった場合は、サーバーが読み込む証明書ファイルに中間 CA が含まれるかを見ます。

## 本番に当てはめるときのチェックリスト

検証できる状態に戻したら、変更前と変更後で同じ観点を使って点検します。

- [ ] RSA と ECDSA の両方で接続し、中間 CA とルート CA の公開鍵を見ます。
- [ ] クロス署名版が送られた場合は、実際に経路に入った証明書を確認します。
- [ ] 該当する CA 鍵があれば、証明書の管理先と置き換えを進めます。
- [ ] 導入後も両方を点検し、手元と Chrome では経路が異なり得ることを踏まえて結果を読みます。

## まとめ

このチェックを両方の接続で行うと、RSA 側の結果だけでは見えなかった中間 CA を確認できます。発行元やリーフの鍵から推定するところで止めず、接続ごとに組まれた経路で CA の公開鍵を追います。

コマンドと点検スクリプトの詳細は、元記事に掲載しています。[ChromeのP-256 CA不信任｜証明書チェーンの点検手順](https://codequest.work/chrome-p256-ca-certificate-chain-check/?utm_source=zenn&utm_medium=article&utm_campaign=chrome-p256-ca-rsa-ecdsa-chain-gap)

---

**筆者について：** Web制作・SEOツール開発を行うフリーランス。[CodeQuest.work](https://codequest.work/?utm_source=zenn&utm_medium=article&utm_campaign=chrome-p256-ca-rsa-ecdsa-chain-gap) で活動中。
[Direbase（ディレベース）](https://seo.codequest.work/?utm_source=zenn&utm_medium=article&utm_campaign=chrome-p256-ca-rsa-ecdsa-chain-gap) — ディレクターも使っているSEO診断ツールを公開中。
