# Observability

production への影響、課金、認証、AI、DB、外部 API、主要な導線が関わる時に読む。目的は、何が成功し、何が失敗し、どこで詰まったかを後から追えるようにすること。

error monitoring、structured log、metrics、trace / request id、business event、alert の要否を決める。error monitoring は Sentry を既定の候補にし、local では送信せず、staging と production で有効にする。原則として 1 project で environment を `staging` / `production` に分け、issue の triage と alert を行う。

AI 機能では、model、gateway、latency、cost proxy、failure reason、user action の結果を必要最小限で記録する。秘密情報、認証情報、支払い情報、要らない直接識別子は、log、metadata、analytics、AI Gateway の metadata に入れない。log は多くの人と system に読まれ、一度送ると消しにくいため。

alert は、ユーザーへの影響、課金への影響、data の破損、認証の障害、外部連携の障害を優先する。鳴りすぎる alert は無視されるようになるため。
