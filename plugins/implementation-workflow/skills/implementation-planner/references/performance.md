# Performance

公開 Web、日常的に使う UI、AI UI、data 量が増える画面、mobile での利用が想定される画面で読む。

Core Web Vitals は LCP、INP、CLS を中心に見て、主要な導線の操作 latency を測る。AI の生成、検索、保存、画面遷移など、ユーザーが待つ箇所には loading / skeleton / progress を設計する。待ち時間そのものより、何が起きているか分からない時間のほうが体験を損なうため。

bundle size、画像、font、third-party script、client-side rendering の量を確かめる。大きな list、table、chart には、pagination、virtualization、server filtering、progressive loading を検討する。

performance の改善は、計測した前後の差分を残す。体感だけでは改善したかどうかを他の人が確かめられないため。
