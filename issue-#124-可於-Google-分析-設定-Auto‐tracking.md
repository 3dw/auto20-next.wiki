## # [bestian](https://github.com/bestian) commented(https://github.com/3dw/auto20-next/issues/124#issue-2355288424)

###  優點: 可以追查用戶進到每一個route的情況

###  技術文檔

https://matteo-gabriele.gitbook.io/vue-gtag/auto-tracking

### 這個頁面是介紹如何在 Vue 應用程式中使用 vue-gtag 套件來實現 Google Analytics 的自動追蹤功能。

### 主要內容包括：

1. **安裝 vue-gtag**：
   - 通過 npm 或 yarn 安裝 vue-gtag 套件。

2. **基本設定**：
   - 在 Vue 應用程式中設定 vue-gtag，比如設定 Google Analytics 的追蹤 ID。

3. **自動追蹤功能**：
   - 說明如何啟用自動追蹤功能，這樣就可以自動追蹤路由變更，並記錄到 Google Analytics 中。
   - 提供一些範例代碼，展示如何進行這些設定。

4. **客製化事件追蹤**：
   - 除了自動追蹤路由變更外，還可以設定一些自定義事件，這些事件可以是你在應用程式中特定操作時需要追蹤的。

### 具體步驟：

1. **安裝 vue-gtag 套件**：
   ```bash
   npm install vue-gtag
   ```
   或者
   ```bash
   yarn add vue-gtag
   ```

2. **在 main.js 中設定 vue-gtag**：
   ```javascript
   import Vue from 'vue';
   import App from './App.vue';
   import VueGtag from 'vue-gtag';

   Vue.use(VueGtag, {
     config: { id: 'GA_TRACKING_ID' }
   });

   new Vue({
     render: h => h(App),
   }).$mount('#app');
   ```

3. **啟用自動追蹤**：
   - 頁面會解釋如何在路由變更時自動發送頁面瀏覽事件到 Google Analytics。這可以通過設定 `enabled` 屬性來控制自動追蹤功能。

4. **追蹤自訂事件**：
   - 可以使用 `this.$gtag.event('event_name', { ...params })` 來手動追蹤事件。

### 總結：

這個頁面主要介紹如何使用 vue-gtag 來在 Vue 應用中集成 Google Analytics，並且自動追蹤使用者行為，包括頁面瀏覽和自定義事件。這樣可以幫助你更好地了解使用者如何與你的應用互動，從而進行更好的優化和改進。

如果你有任何具體的問題或需要更多詳細的解釋，隨時告訴我！