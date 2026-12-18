<!-- [COIN] コインページ（2026-12-18 追加）
     無効化する場合は、このファイルと、導線側の「[COIN]」目印ブロックを
     コメントアウト／削除するだけでよい。 -->
<template lang="pug">
v-card(style="width: 100%; height: 100%;")
  v-card-actions
    .ml-2(style="font-size: 1.3em;") コイン
    v-spacer
    v-btn(text icon="mdi-close" @click="$router.back()")
  v-card-text
    p 毎日初回ログインでログインボーナス500コイン。招待コードを使うと特典コインがもらえます。
    //- [COIN] ここからコイン表示（コメントアウトで無効化）
    CoinPanel
    //- [COIN] ここまで
</template>
