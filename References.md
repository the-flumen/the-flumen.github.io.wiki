### notion to github page

**1. Notion API** 

   * Notion API 사용: Notion API를 사용해 특정 페이지나 데이터베이스에서 글을 가져와 GitHub 블로그의 Markdown 파일로 변환한 후 게시할 수 있습니다

   * GitHub Actions나 CRON 작업을 설정해 일정 시간마다 자동으로 가지고 오도록 해야함. 


**2. 노션 글을 Markdown으로 변환 후 GitHub Pages에 반영 (Markdown 변환 자동화)**

   * [Notion SDK](https://github.com/makenotion/notion-sdk-js)
   
     * Notion API를 직접 사용하여 Notion 페이지 데이터를 JSON 형식으로 가져온 후, 이를 Markdown 포맷으로 변환하는 스크립트를 작성할 수 있음

     * 장점: 공식적으로 지원되는 SDK로, 유연하게 Notion의 데이터를 가져오고 가공할 수 있음

   * [Notion-Exporter](https://github.com/jamalex/notion-py)
   
     * Python 기반의 Notion API 클라이언트로, Notion의 데이터를 가져와 Markdown으로 변환하거나 다른 포맷으로 내보낼 수 있음
   
     * Python 스크립트를 사용해 Notion 페이지를 쉽게 자동화할 수 있으며, 필요에 따라 커스터마이징 가능
   
   * 오픈소스, 변환 자동화


**3. Notion to GitHub 블로그 자동화 서비스**

   * [zapier](https://zapier.com/apps/notion/integrations?utm_source=google&utm_medium=cpc&utm_campaign=gaw-gbl-nua-evr-search_brand_alldev_prospecting_integrations_core_d1-ads&utm_term=zapier%20notion&utm_content=1009871&utm_ads_campaign_id=17613359694&utm_ads_adset_id=139730159898&utm_ads_ad_id=630157948766&gad_source=1&gclid=CjwKCAjwreW2BhBhEiwAavLwfP_zHU-PCugqkNshu4UC69jFkZiIWCbj24y-A9HxkyV0PJhj4pWJbxoCv2UQAvD_BwE) 또는 [Make(구 Integromat)](https://www.make.com/en?utm_campaign=gg-dg-apac-demandgen-search-brand&utm_source=google&utm_medium=cpc&utm_content=integromat&utm_term=integromat%20make&gad_source=1&gclid=CjwKCAjwreW2BhBhEiwAavLwfEDSZdOY-HmnGTozVOFkWR-ExDFrW3TSfbj12-KfXKqpJLFJyvHjJhoCh8AQAvD_BwE) 같은 자동화 도구를 사용하여 Notion에 새 글이 작성되면 이를 자동으로 GitHub Pages로 전송하거나 블로그에 업데이트하도록 설정할 수 있음

