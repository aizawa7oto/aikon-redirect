# aikon-redirect

ai-kon.net（www.ai-kon.net）を、新しいホームページ https://www.aizawanotes.com/aikon/ へ転送するためのリポジトリ（GitHub Pages）。

- どのページを開いても（存在しないページでも 404.html で）https://www.aizawanotes.com/aikon/ へ移動する。団員専用ページ（/member/ で始まるアドレス）だけは https://www.aizawanotes.com/aikon/member/ へ。
- DNS（ムームーDNS）：www は CNAME で aizawa7oto.github.io、www なしは A で 185.199.108.153・185.199.109.153・185.199.110.153・185.199.111.153。
- 2027-01-01 の公開にあわせて作った。
