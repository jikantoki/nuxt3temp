<!-- [COIN] コイン・ログボ・招待コード表示パネル（2026-12-18 追加）
     無効化したい場合は、このコンポーネントを使っている箇所の
     「[COIN]」目印コメント付きブロックをコメントアウトするだけでよい。
     このファイル自体は残っていても表示されず、ビルドにも影響しない。 -->
<template>
  <v-card v-if="visible" class="coin-panel" elevation="2">
    <v-card-text>
      <div class="coin-balance">🪙 {{ balance.toLocaleString() }} コイン</div>
      <p v-if="message" class="coin-message">{{ message }}</p>
      <v-btn size="small" :loading="loading" @click="claimLoginBonus(false)">
        ログインボーナス（毎日初回 {{ loginBonus }} コイン）
      </v-btn>
      <div v-if="invite" class="coin-invite">
        <p>あなたの招待コード: <strong>{{ invite.inviteCode }}</strong></p>
        <p class="coin-note">
          使ってくれた人が翌日以降も来てくれると {{ invite.inviterBonusCoins }} コインもらえます
          （招待済み {{ invite.inviteeCount }} 人）
        </p>
        <template v-if="invite.canRedeem">
          <v-text-field
            v-model="inviteInput"
            label="招待コード（8文字）"
            maxlength="8"
            density="compact"
            hide-details
          />
          <v-btn size="small" :loading="loading" @click="redeemInvite">
            招待コードを使って {{ invite.inviteeBonusCoins }} コインもらう
          </v-btn>
        </template>
        <p v-else-if="invite.redeemed" class="coin-note">招待コードは使用済みです</p>
      </div>
      <div v-if="history.length" class="coin-history">
        <p v-for="(h, i) in history.slice(0, 10)" :key="i">
          {{ h.delta > 0 ? '+' : '' }}{{ h.delta.toLocaleString() }}（{{ h.reason }}）
        </p>
      </div>
    </v-card-text>
  </v-card>
</template>

<script lang="ts">
import mixins from '~/mixins/mixins'

export default {
  mixins: [mixins],
  data() {
    return {
      myProfile: (typeof useUserStore === 'function' ? useUserStore() : {}) as any,
      visible: false,
      loading: false,
      balance: 0,
      loginBonus: 500,
      invite: null as any,
      history: [] as any[],
      inviteInput: '',
      message: '',
      autoClaimTried: false,
    }
  },
  mounted() {
    this.load()
  },
  methods: {
    authHeader() {
      return { id: this.myProfile.userId, token: this.myProfile.userToken }
    },
    async load() {
      if (!this.myProfile.userId) return
      try {
        const res: any = await this.sendAjaxWithAuth('/getCoin.php', this.authHeader())
        const body = typeof res.body === 'string' ? JSON.parse(res.body) : res.body
        if (body?.status === 'ok') {
          this.balance = body.balance
          this.loginBonus = body.loginBonus
          this.invite = body.invite
          this.history = body.history ?? []
          this.visible = true
          if (!this.autoClaimTried) {
            this.autoClaimTried = true
            await this.claimLoginBonus(true)
          }
        }
      } catch {
        // コインAPIが未デプロイでも画面は壊さない（非表示のまま）
      }
    },
    async claimLoginBonus(auto = false) {
      this.loading = true
      this.message = ''
      try {
        const res: any = await this.sendAjaxWithAuth('/claimLoginBonus.php', this.authHeader())
        const body = typeof res.body === 'string' ? JSON.parse(res.body) : res.body
        if (body?.status === 'ok') {
          this.balance = body.balance
          this.message = body.claimed
            ? `ログインボーナス ${body.bonus} コインを受け取りました！`
            : auto
              ? ''
              : '今日のログインボーナスは受け取り済みです'
          this.load()
        }
      } catch {
        this.message = 'ログインボーナスの受け取りに失敗しました。ボタンで再試行できます'
      } finally {
        this.loading = false
      }
    },
    async redeemInvite() {
      this.loading = true
      this.message = ''
      try {
        const res: any = await this.sendAjaxWithAuth('/redeemInviteCode.php', {
          ...this.authHeader(),
          invitecode: this.inviteInput.trim().toUpperCase(),
        })
        const body = typeof res.body === 'string' ? JSON.parse(res.body) : res.body
        if (body?.status === 'ok') {
          this.balance = body.balance
          this.message = '招待コード特典を受け取りました！'
          this.load()
        } else {
          this.message = body?.reason ?? '招待コードを使えませんでした'
        }
      } catch {
        this.message = '通信に失敗しました。時間をおいて試してください'
      } finally {
        this.loading = false
      }
    },
  },
}
</script>

<style scoped>
.coin-panel { margin: 1em 0; }
.coin-balance { font-size: 1.3em; font-weight: bold; margin-bottom: 0.5em; }
.coin-message { color: rgb(var(--v-theme-primary)); }
.coin-invite { margin-top: 1em; display: flex; flex-direction: column; gap: 0.5em; }
.coin-note { opacity: 0.8; font-size: 0.9em; }
.coin-history { margin-top: 1em; font-size: 0.9em; opacity: 0.85; }
</style>
