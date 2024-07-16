https://stackoverflow.com/questions/69711731/embedding-a-notion-page-in-an-html-page

The only options are:
唯一的選項是：

using the official Notion API
使用官方 Notion API

using tools like [embednpages.com](https://www.embednpages.com/) that generates an iframe snippet for your Notion page.
使用 embednpages.com 等工具為您的 Notion 頁面生成 iframe 代碼段。

**The 3rd party for notion embeded :**

* https://www.embednotionpages.com/embeds
* https://www.notioniframe.com/
* https://www.embednpages.com/

 h1.ui.header 友站連結
  ui.list 
    a.item(href="https://galacticproject.notion.site/d7477db76ecd4ff3b453a39ba21d97ef",
      target="_blank", rel="noopener noreferrer")
      | 1. 星河計畫 - 自學生經驗匯流

      iframe(
      src="https://xw9nw431joj2qm.embednotionpage.com/a0a32d5d4ddf43b28ae6a73c073e1c8c?v=72e87b01f9844b849d442458fe46aa04"
  style="width: 100%; height: 500px; border: none !important; padding: 0;"
      width="100%"
      height="800px"
      frameborder="0"
      allowfullscreen
    )