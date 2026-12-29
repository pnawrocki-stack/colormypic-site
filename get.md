---
layout: default
title: Get the app
description: Turn any photo into a printable coloring page. Free to try on iPhone and Android.
image: /assets/get/app-icon.png
permalink: /get/
---

<style>
  .get { text-align: center; max-width: 460px; margin: 24px auto 48px; }
  .get-icon { display: block; width: 128px; height: 128px; margin: 0 auto 24px; border-radius: 22.5%; box-shadow: 0 12px 36px rgba(0, 0, 0, .4); }
  .get h2 { margin: 0 0 12px; }
  .get p { margin: 0 0 28px; }
  .get-badges { display: flex; flex-wrap: wrap; justify-content: center; align-items: center; gap: 20px; }
  .get-badges a { display: block; line-height: 0; }
  .get-badges img { display: block; max-width: none; background: none; border: 0; }
  .get-apple img { height: 56px; width: 168px; }
  /* Google's official file has empty space around the badge: pull it in so both look the same height */
  .get-google img { height: 83px; width: 215px; margin: -13.5px; }
  .get-ios .get-apple, .get-android .get-google { order: -1; }
  .get .get-note { margin: 28px 0 0; font-size: 14px; opacity: .7; }
</style>

<div class="get" id="get">
  <img class="get-icon" src="/assets/get/app-icon.png" width="128" height="128" alt="ColorMyPic app icon">
  <h2>Turn your photo into a coloring page</h2>
  <p>Pick a photo, print the page, hand over the crayons. Free to try.</p>
  <div class="get-badges">
    <a class="get-apple" href="https://apps.apple.com/app/id6788884506"><img src="https://toolbox.marketingtools.apple.com/api/v2/badges/download-on-the-app-store/black/en-us" alt="Download on the App Store"></a>
    <a class="get-google" id="get-google" href="https://play.google.com/store/apps/details?id=com.pastimecode.colormypic"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play"></a>
  </div>
  <p class="get-note">Google Play and the Google Play logo are trademarks of Google LLC. App Store is a service mark of Apple Inc.</p>
</div>

<script>
  (function () {
    var google = document.getElementById("get-google");
    // colormypic.app/get/?s=instagram -> shows up as source "instagram" in Google Play Console
    var source = (/[?&]s=([a-z0-9_-]{1,30})/i.exec(location.search) || [])[1] || "website";
    google.href += "&referrer=" + encodeURIComponent("utm_source=" + source + "&utm_medium=get_page");

    var ua = navigator.userAgent;
    var ios = /iPhone|iPad|iPod/.test(ua) || (/Macintosh/.test(ua) && navigator.maxTouchPoints > 1);
    var android = /Android/.test(ua);
    if (!ios && !android) return; // computers just see both badges

    document.getElementById("get").className += ios ? " get-ios" : " get-android";
    // Send phones to their store once per visit, so the back button still shows this page.
    try {
      if (sessionStorage.getItem("get-sent")) return;
      sessionStorage.setItem("get-sent", "1");
    } catch (e) { return; }
    var link = ios ? document.querySelector(".get-apple") : google;
    setTimeout(function () { location.href = link.href; }, 600);
  })();
</script>
