<script>
    export let publishedDate; // Kept to avoid breaking parent, but unused now
    export let updatedDate;   // Kept to avoid breaking parent, but unused now

    export let line1 = "নির্বাচন ২০২৬";
    export let title = "কথার বন্যায় নিরবতার রাজনীতি";
    export let standfirst = "দুই প্রধান দলের শীর্ষ নেতার নির্বাচনী জনসভাগুলোর বক্তব্য বিশ্লেষণ করে দেখেছে দ্য হুইসেল।";
</script>
  
<div class="headline-container">
    <h1 class="article-headline">
        <span class="line-1">{line1}</span>
        <span class="line-2">{title}</span>
    </h1>
    
    <p class="standfirst-text">
        {standfirst}
    </p>

    <!-- Updated Credit Section in 3 Lines -->
    <div class="byline">
        <p>বদরুদ্দোজা বাবু, কে পি আদনান, আশরাফুল হক ও আবু সাঈদ</p>
        <p>ডেটা, ভিজ্যুয়ালাইজেশন ও ওয়েব ডেভেলপমেন্ট: মুহাম্মদ ইমরান</p>
        <p class="date-line">১০ ফেব্রুয়ারি, ২০২৬</p>
    </div>
</div>
  
<style>
    .headline-container {
        max-width: 680px; 
        margin: 0 auto;
        padding: 4rem 24px 0 24px; 
        text-align: center;
        font-family: 'Tiro Bangla', serif;
    }
  
    .article-headline {
      font-weight: bold;
      line-height: 1.1;
      margin: 0 0 2rem 0;
    }
  
    .article-headline span {
      display: block;
    }
    
    .line-1 {
      color: #5f0d0d;
      font-size: 1.7rem;
      margin-bottom: 0.5rem;
    }
  
    .line-2 {
      color: #1a1a1a;
      font-size: 3.2rem; /* Slightly larger for emphasis */
    }

    .standfirst-text {
      font-size: 1.35rem;
      color: #333;
      line-height: 1.6;
      margin: 0 0 2.5rem 0;
    }

    .byline {
      font-size: 1.1rem;
      color: #444;
      line-height: 1.8;
      padding-bottom: 4rem;
      border-top: 1px solid #eee; /* Optional: adds a subtle separator */
      padding-top: 1.5rem;
    }

    .byline p {
      margin: 0;
    }

    .date-line {
      color: #666;
      margin-top: 0.5rem !important;
    }

    @media (max-width: 700px) { 
      .headline-container { padding: 3rem 5vw 0 5vw; }
      .line-1 { font-size: 1.5rem; }
      .line-2 { font-size: 2.2rem; }
      .standfirst-text { font-size: 1.10rem; }
      .byline { font-size: .85rem; }
    }
</style>