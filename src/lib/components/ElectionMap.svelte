<script>
  import { onMount } from 'svelte';
  import { base } from '$app/paths';
  import { csvParse } from 'd3-dsv';
  import mapboxgl from 'mapbox-gl';
  import 'mapbox-gl/dist/mapbox-gl.css';

  let map;
  let mapContainer;
  const token = 'pk.eyJ1IjoiaW1yYW5kYXRhIiwiYSI6ImNtbGdlOHoybTBhZnUzZXMzNmR2cHk4Z3gifQ.0HtlQEAnSER3sTLF-EoUKw';

  // Changed default filter to tariq
  let activeFilter = 'tariq'; 
  let tariqV = [], shafiqV = [];

  // Tooltip state
  let tooltipVisible = false;
  let tooltipText = "";
  let tooltipPos = { x: 0, y: 0 };

  const districtNamesBN = {
    'Dhaka': 'ঢাকা', 'Faridpur': 'ফরিদপুর', 'Gazipur': 'গাইপুর', 'Gopalganj': 'গোপালগঞ্জ',
    'Kishoreganj': 'কিশোরগঞ্জ', 'Madaripur': 'মাদারীপুর', 'Manikganj': 'মানিকগঞ্জ', 'Munshiganj': 'মুন্সীগঞ্জ',
    'Narayanganj': 'নারায়ণগঞ্জ', 'Narsingdi': 'নরসিংদী', 'Rajbari': 'রাজবাড়ী', 'Shariatpur': 'শরীয়তপুর',
    'Tangail': 'টাঙ্গাইল', 'Chattogram': 'চট্টগ্রাম', 'Chittagong': 'চট্টগ্রাম', 'Bandarban': 'বান্দরবান',
    'Brahmanbaria': 'ব্রাহ্মণবাড়িয়া', 'Chandpur': 'চাঁদপুর', 'Cox\'s Bazar': 'কক্সবাজার', 'Cumilla': 'কুমিল্লা',
    'Comilla': 'কুমিল্লা', 'Feni': 'ফেনী', 'Khagrachhari': 'খাগড়াছড়ি', 'Lakshmipur': 'লক্ষ্মীপুর',
    'Laxmipur': 'লক্ষ্মীপুর', 'Noakhali': 'নোয়াখালী', 'Rangamati': 'রাঙ্গামাটি', 'Barishal': 'বরিশাল',
    'Barisal': 'বরিশাল', 'Barguna': 'বরগুনা', 'Bhola': 'ভোলা', 'Jhalokati': 'ঝালকাঠি',
    'Patuakhali': 'পটুয়াখালী', 'Pirojpur': 'পিরোজপুর', 'Khulna': 'খুলনা', 'Bagerhat': 'বাগেরহাট',
    'Chuadanga': 'চুয়াডাঙ্গা', 'Jashore': 'যশোর', 'Jessore': 'যশোর', 'Jhenaidah': 'ঝিনাইদহ',
    'Kushtia': 'কুষ্টিয়া', 'Magura': 'মাগুরা', 'Meherpur': 'মেহেরপুর', 'Narail': 'নড়াইল',
    'Satkhira': 'সাতক্ষীরা', 'Rajshahi': 'রাজশাহী', 'Bogura': 'বগুড়া', 'Bogra': 'বগুড়া',
    'Joypurhat': 'জয়পুরহাট', 'Naogaon': 'নওগাঁ', 'Natore': 'নাটোর', 'Chapainawabganj': 'চাঁপাইনবাবগঞ্জ',
    'Pabna': 'পাবনা', 'Sirajganj': 'সিরাজগঞ্জ', 'Sylhet': 'সিলেট', 'Habiganj': 'হবিগঞ্জ',
    'Moulvibazar': 'মৌলভীবাজার', 'Sunamganj': 'সুনামগঞ্জ', 'Rangpur': 'রংপুর', 'Dinajpur': 'দিনাজপুর',
    'Gaibandha': 'গাইবান্ধা', 'Kurigram': 'কুড়িগ্রাম', 'Lalmonirhat': 'লালমনিরহাট', 'Nilphamari': 'নীলফামারী',
    'Panchagarh': 'পঞ্চগড়', 'Thakurgaon': 'ঠাকুরগাঁও', 'Mymensingh': 'ময়মনসিংহ', 'Jamalpur': 'জামালপুর',
    'Netrokona': 'নেত্রকোনা', 'Sherpur': 'শেরপুর'
  };

  const norm = (n) => {
    const table = { 
        'Chattogram': 'Chittagong', 'Barishal': 'Barisal', 'Cumilla': 'Comilla', 
        'Jashore': 'Jessore', 'Bogura': 'Bogra', 'Munshiganj': 'Mushiganj' 
    };
    return table[n] || n;
  };

  onMount(async () => {
    const csvRes = await fetch(`${base}/data/election_map.csv`);
    const csvText = await csvRes.text();
    const csvData = csvParse(csvText);

    csvData.forEach(d => {
      const en = d.district_en.trim();
      if (d.tariq_v === '1') tariqV.push(norm(en));
      if (d.shafiq_v === '1') shafiqV.push(norm(en));
    });

    mapboxgl.accessToken = token;
    map = new mapboxgl.Map({
      container: mapContainer,
      style: 'mapbox://styles/mapbox/light-v11',
      center: [90.35, 23.8],
      zoom: 6.5,
      scrollZoom: false,
      dragPan: false,
      dragRotate: false,
      doubleClickZoom: false,
      touchZoomRotate: false,
      attributionControl: false
    });

    map.on('load', async () => {
      map.getStyle().layers.forEach(l => {
        if (l.id !== 'background') map.setLayoutProperty(l.id, 'visibility', 'none');
      });

      const geoRes = await fetch(`${base}/data/bd_districts.json`);
      const geojson = await geoRes.json();
      map.addSource('districts', { type: 'geojson', data: geojson });

      map.addLayer({
        id: 'district-fill',
        type: 'fill',
        source: 'districts',
        paint: { 'fill-color': '#ffffff', 'fill-opacity': 0.7 }
      });

      map.addLayer({
        id: 'district-borders',
        type: 'line',
        source: 'districts',
        paint: { 'line-color': '#333', 'line-width': 0.6 }
      });

      updateMap();
      map.fitBounds([[88.01, 20.67], [92.67, 26.63]], { padding: 40, animate: false });

      map.on('mousemove', 'district-fill', (e) => {
        if (e.features.length > 0) {
          const enName = e.features[0].properties.ADM2_EN;
          const bnName = districtNamesBN[enName];
          if (bnName) {
            tooltipText = bnName;
            tooltipPos = { x: e.point.x, y: e.point.y };
            tooltipVisible = true;
          }
        }
      });
      map.on('mouseleave', 'district-fill', () => { tooltipVisible = false; });
    });
  });

  function updateMap() {
    if (!map || !map.getLayer('district-fill')) return;
    let colorExp = ['match', ['get', 'ADM2_EN']];
    
    // Removed both case
    if (activeFilter === 'tariq') colorExp.push(tariqV, '#10b981');
    else if (activeFilter === 'shafiq') colorExp.push(shafiqV, '#b91c1b');
    
    colorExp.push('#ffffff');
    map.setPaintProperty('district-fill', 'fill-color', colorExp);
  }

  $: if (activeFilter && map) updateMap();
</script>

<div class="map-wrapper">
  <div class="header-ui">
    <div class="pill-nav">
      <!-- Removed Both button -->
      <button class:active={activeFilter === 'tariq'} on:click={() => activeFilter = 'tariq'}>
        <span class="sq tariq"></span> তারেক রহমান
      </button>
      <button class:active={activeFilter === 'shafiq'} on:click={() => activeFilter = 'shafiq'}>
        <span class="sq shafiq"></span> শফিকুর রহমান
      </button>
    </div>
  </div>

  <div class="map-frame-wrapper">
    <div bind:this={mapContainer} class="map-frame"></div>
    {#if tooltipVisible}
      <div class="map-tooltip" style="left: {tooltipPos.x}px; top: {tooltipPos.y - 40}px;">
        {tooltipText}
      </div>
    {/if}
  </div>

  <p class="map-caption">২০ দিনের নির্বাচনী সফরে তারেক রহমান ও ডা. শফিকুর রহমান যেসব জেলা ঘুরেছেন।</p>
</div>

<style>
  .map-wrapper {
    width: 920px;
    max-width: 96vw;
    margin: 4.5rem auto;
    font-family: 'Tiro Bangla', serif;
  }
  .map-frame-wrapper { position: relative; width: 100%; }
  .map-frame {
    width: 100%; height: 720px; border: 2px solid #000;
    background: #fff; border-radius: 4px; overflow: hidden; cursor: crosshair;
  }
  .map-tooltip {
    position: absolute; pointer-events: none; background: #000; color: #fff;
    padding: 6px 12px; border-radius: 4px; font-size: 1.1rem; font-weight: bold;
    z-index: 100; white-space: nowrap; transform: translateX(-50%);
    box-shadow: 0 4px 12px rgba(0,0,0,0.3);
  }
  .header-ui { display: flex; justify-content: center; margin-bottom: 25px; }
  .pill-nav {
    display: flex; gap: 8px; background: #f1f1f1;
    padding: 6px; border-radius: 12px; border: 1px solid #ddd;
  }
  .pill-nav button {
    display: flex; align-items: center; gap: 8px;
    background: transparent; border: none; padding: 8px 20px; border-radius: 8px;
    cursor: pointer; font-size: 1rem; font-weight: bold;
    transition: all 0.2s ease; font-family: inherit;
  }
  .pill-nav button.active { 
    background: #fff; border: 1px solid #ccc; 
    box-shadow: 0 2px 4px rgba(0,0,0,0.06); color: #000; 
  }
  .pill-nav button:not(.active) { color: #666; }
  .sq { width: 14px; height: 14px; border-radius: 2px; }
  .tariq { background: #10b981; }
  .shafiq { background: #b91c1b; }
  .map-caption { text-align: center; margin-top: 15px; font-size: 0.95rem; color: #555; font-style: italic; }

  @media (max-width: 920px) {
    .map-wrapper { width: 100vw; margin: 3rem 0; padding: 0 10px; box-sizing: border-box; }
    .map-frame { height: 500px; border-left: none; border-right: none; }
    .pill-nav { flex-wrap: wrap; justify-content: center; }
  }
</style>