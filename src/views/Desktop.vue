<template>
<div class="desktop" :class="currentTheme" :style="wallpaper ? 'background-image:url('+wallpaper+');background-size:cover;background-position:center' : ''" @click="backgroundClick" @contextmenu.prevent @selectstart.prevent @dragstart.prevent @copy.prevent @cut.prevent>
  <div class="content-scroll">
    <div ref="pagesEl" class="desktop-pages" @scroll.passive="onScroll">
      <section v-for="(page, pi) in pages" :key="page.id" class="desktop-page">
        <div class="desktop-grid">
          <div v-for="id in page.ids" :key="id" class="desktop-tile" :class="['tile-'+items[id].component,{editing:editMode,dragging:dragId===id,'drop-target':dragTargetId===id}]" :data-item-id="id" :style="tileStyle(items[id],page,id)"
            @pointerdown="pointerDown($event,id)" @pointermove="pointerMove" @pointerup="pointerEnd" @pointercancel="pointerEnd" @click.stop="tileClick(id)" @contextmenu.prevent @copy.prevent @cut.prevent>
            <template v-if="items[id].component==='hero'">
              <div class="hero-card">
                <div class="avatar-box" @click.stop="avatarClick"><img v-if="avatar" :src="avatar" class="avatar-img"><svg v-else viewBox="0 0 24 24" class="placeholder-avatar" fill="none" stroke="currentColor" stroke-width="1.5"><circle cx="12" cy="8" r="4"/><path d="M20 21a8 8 0 00-16 0"/></svg><input ref="avatarInput" type="file" accept="image/*" class="hidden" @change="onAvatar"></div>
                <div class="info-box"><span class="clock-time">{{time}}</span><div class="date-row">{{date}}</div><div class="quote-text"  :contenteditable="quoteEditing" @click.stop="quoteClick" @blur="saveQuote" @keydown.enter.prevent="$event.target.blur()">{{quote||'点击编辑签名'}}</div></div>
              </div>
            </template>
            <template v-else-if="items[id].component==='image'">
              <div class="large-card right-blank" @click.stop="widgetClick"><img v-if="widget" :src="widget" class="widget-img"><span v-else class="blank-placeholder">图片/挂件区</span><input ref="widgetInput" type="file" accept="image/*" class="hidden" @change="onWidget"></div>
            </template>
            <template v-else-if="items[id].component==='diary'">
              <div class="large-card rect" @click.stop="!editMode&&go('/diary')"><component :is="DiaryIcon" class="icon-svg large-svg"/><span class="rect-title">日记</span><span class="rect-sub">记录今天的心情...</span></div>
            </template>
            <template v-else-if="items[id].component==='app'">
              <div class="app-cell" @click.stop="!editMode&&go(items[id].route)"><div class="small-card"><img v-if="customIcons[items[id].iconKey]" :src="customIcons[items[id].iconKey]" class="custom-icon"><component v-else :is="iconMap[items[id].iconKey]" class="icon-svg"/></div><span class="card-label">{{items[id].label}}</span></div>
            </template>
            <div v-if="editMode" class="tile-controls" data-control @click.stop>
              <button v-if="pi>0" type="button" aria-label="移到上一页" @click="moveToPage(id,pi-1)">‹</button><button v-if="pi<pages.length-1" type="button" aria-label="移到下一页" @click="moveToPage(id,pi+1)">›</button>
            </div>
          </div>
          <div v-if="editMode && dragId && dropCell && page.ids.includes(dragId)" class="drop-preview" :style="dropPreviewStyle()"></div>
        </div>
        <div v-if="page.ids.length===0" class="empty-hint">空白页<br>从其他页面选择组件并移动到这里</div>
      </section>
    </div>
    <div class="page-toolbar">
      <div class="page-dots"><button v-for="(p,i) in pages" :key="p.id" class="dot" :class="{active:activePage===i}" @click.stop="goPage(i)" :aria-label="'第'+(i+1)+'页'"></button></div>
      <div v-if="editMode" class="page-actions" data-control><button type="button" @click.stop="addPage">＋ 添加页</button><button v-if="pages[activePage]?.ids.length===0&&pages.length>1" type="button" class="delete" @click.stop="deletePage(activePage)">删除空白页</button></div>
    </div>
  </div>
  <div class="dock-container"><div class="dock">
    <div class="dock-item" @click="go('/messages')"><component :is="WechatIcon" class="icon-svg"/><span>短信</span></div>
    <div class="dock-item"><component :is="RegexIcon" class="icon-svg"/><span>正则</span></div>
    <div class="dock-item" @click="go('/world-book')"><component :is="WorldIcon" class="icon-svg"/><span>世界书</span></div>
  </div></div>
</div>
</template>
<script setup>
import {ref,computed,onMounted,onUnmounted,nextTick,h} from 'vue';
import {useRouter} from 'vue-router';
import {assetService} from '../services/db.js';
const router=useRouter(),now=ref(new Date());
let timer,holdTimer,saveTimer,candidate=null,suppressClick=false;
const wallpaper=ref(''),currentTheme=ref(localStorage.getItem('systemTheme')||'theme-minimal'),avatar=ref(''),widget=ref(''),quote=ref(''),customIcons=ref({}),quoteEditing=ref(false);
const avatarInput=ref(null),widgetInput=ref(null),pagesEl=ref(null),activePage=ref(0),editMode=ref(false),dragId=ref(null),dragTargetId=ref(null),dropCell=ref(null);
const KEY='smallcloud_desktop_pages_v1';
const defaults=()=>({
 hero:{id:'hero',component:'hero',width:4,height:2},
 chat:{id:'chat',component:'app',label:'微信',iconKey:'chat',route:'/chats'},
 forum:{id:'forum',component:'app',label:'论坛',iconKey:'forum'},
 search:{id:'search',component:'app',label:'查手机',iconKey:'search'},
 date:{id:'date',component:'app',label:'约会',iconKey:'date'},
 widget:{id:'widget',component:'image',width:2,height:2},
 diary:{id:'diary',component:'diary',width:2,height:2,route:'/diary'},
 games:{id:'games',component:'app',label:'游戏',iconKey:'games',route:'/games'},
 read:{id:'read',component:'app',label:'阅读',iconKey:'read'},
 gacha:{id:'gacha',component:'app',label:'账本',iconKey:'gacha'},
 settings:{id:'settings',component:'app',label:'设置',iconKey:'settings',route:'/settings'},
 char:{id:'char',component:'app',label:'char',iconKey:'char',route:'/char'},
 style:{id:'style',component:'app',label:'美化',iconKey:'style',route:'/style-import'}
});
const items=ref({}),pages=ref([]);
const originalFirstPagePositions={hero:{x:0,y:0},chat:{x:0,y:2},forum:{x:1,y:2},search:{x:0,y:3},date:{x:1,y:3},widget:{x:2,y:2},diary:{x:0,y:4},games:{x:2,y:4},read:{x:3,y:4},gacha:{x:2,y:5},settings:{x:3,y:5}};
const makeDefault=()=>{items.value=defaults();items.value.hero.height=2;pages.value=[{id:'page-1',ids:['hero','chat','forum','search','date','widget','diary','games','read','gacha','settings'],positions:{...originalFirstPagePositions}},{id:'page-2',ids:['char','style'],positions:{char:{x:0,y:0},style:{x:1,y:0}}}];pages.value.forEach(layoutPage);};
const sizeOf=id=>({w:Math.max(1,Math.min(4,Number(items.value[id]?.width)||1)),h:Math.max(1,Number(items.value[id]?.height)||1)});
const overlaps=(a,b)=>a.x<b.x+b.w&&a.x+a.w>b.x&&a.y<b.y+b.h&&a.y+a.h>b.y;
const layoutPage=page=>{
 page.positions=page.positions||{};const placed=[];
 for(const id of page.ids){
  const z=sizeOf(id),saved=page.positions[id];let x=saved&&Number.isFinite(saved.x)?Math.max(0,Math.min(4-z.w,Math.floor(saved.x))):0,y=saved&&Number.isFinite(saved.y)?Math.max(0,Math.floor(saved.y)):0;
  if(placed.some(p=>overlaps({x,y,w:z.w,h:z.h},p))){
   let found=false;for(let row=0;!found&&row<500;row++){for(let col=0;col<=4-z.w;col++){if(!placed.some(p=>overlaps({x:col,y:row,w:z.w,h:z.h},p))){x=col;y=row;found=true;break;}}}
  }else if(!saved){let found=false;for(let row=0;!found&&row<500;row++){for(let col=0;col<=4-z.w;col++){if(!placed.some(p=>overlaps({x:col,y:row,w:z.w,h:z.h},p))){x=col;y=row;found=true;break;}}}}
  page.positions[id]={x,y};placed.push({x,y,w:z.w,h:z.h});
 }
};
const restore=()=>{
 makeDefault();const raw=localStorage.getItem(KEY);if(!raw)return;
 try{
  const v=JSON.parse(raw);if(!Array.isArray(v.pages)||!Array.isArray(v.items))return;
  const base=defaults(),merged={...base};for(const x of v.items)if(x&&typeof x.id==='string'&&x.component)merged[x.id]={...base[x.id],...x};
  const seen=new Set(),restored=v.pages.filter(p=>p&&Array.isArray(p.ids)).map(p=>({id:p.id||('page-'+Date.now()),ids:p.ids.filter(id=>merged[id]&&!seen.has(id)&&(seen.add(id),true)),positions:p.positions||{}}));
  // v1/v2 布局采用旧的自动流式排列；升级时恢复截图中的经典首屏构图。
  if((Number(v.version)||1)<3&&restored.length){
   merged.hero.height=2;
   const first=restored[0];first.positions={...(first.positions||{})};
   for(const [id,pos] of Object.entries(originalFirstPagePositions))if(first.ids.includes(id))first.positions[id]={...pos};
   if(restored[1]){restored[1].positions={...(restored[1].positions||{})};if(restored[1].ids.includes('char'))restored[1].positions.char={x:0,y:0};if(restored[1].ids.includes('style'))restored[1].positions.style={x:1,y:0};}
  }
  Object.keys(merged).forEach(id=>{if(!seen.has(id)){if(!restored.length)restored.push({id:'page-1',ids:[]});restored[0].ids.push(id);}});
  if(restored.length){items.value=merged;pages.value=restored;pages.value.forEach(layoutPage);}
 }catch(err){console.warn('桌面布局读取失败，已使用默认布局。',err);}
};
const save=()=>{clearTimeout(saveTimer);saveTimer=setTimeout(()=>localStorage.setItem(KEY,JSON.stringify({version:3,pages:pages.value.map(p=>({id:p.id,ids:[...p.ids],positions:{...p.positions}})),items:Object.values(items.value)})),100);};
const tileStyle=(x,page,id)=>{const p=page.positions?.[id]||{x:0,y:0};return {gridColumn:(p.x+1)+' / span '+Math.max(1,Math.min(4,Number(x.width)||1)),gridRow:(p.y+1)+' / span '+Math.max(1,Number(x.height)||1)};};
const dropPreviewStyle=()=>{const p=dropCell.value,z=sizeOf(dragId.value);return p?{gridColumn:(p.x+1)+' / span '+z.w,gridRow:(p.y+1)+' / span '+z.h}:{}};
const time=computed(()=>String(now.value.getHours()).padStart(2,'0')+':'+String(now.value.getMinutes()).padStart(2,'0'));
const date=computed(()=>{const d=now.value;return (d.getMonth()+1)+'/'+d.getDate()+' 周'+['日','一','二','三','四','五','六'][d.getDay()];});
const go=path=>{if(path)router.push(path);};
const onScroll=()=>{if(pagesEl.value)activePage.value=Math.max(0,Math.min(pages.value.length-1,Math.round(pagesEl.value.scrollLeft/Math.max(1,pagesEl.value.clientWidth))));};
const goPage=async i=>{if(i<0||i>=pages.value.length)return;activePage.value=i;await nextTick();pagesEl.value?.scrollTo({left:i*pagesEl.value.clientWidth,behavior:'smooth'});};
const addPage=async()=>{pages.value.push({id:'page-'+Date.now()+'-'+Math.random().toString(36).slice(2,6),ids:[],positions:{}});save();await goPage(pages.value.length-1);};
const deletePage=i=>{if(pages.value.length<=1||!pages.value[i]||pages.value[i].ids.length)return;pages.value.splice(i,1);save();goPage(Math.min(i,pages.value.length-1));};
const moveToPage=(id,i)=>{const from=pages.value.find(p=>p.ids.includes(id)),to=pages.value[i];if(!from||!to||from===to)return;from.ids.splice(from.ids.indexOf(id),1);delete from.positions[id];to.ids.push(id);to.positions[id]={x:0,y:0};layoutPage(to);save();};
const removeDragGhost=()=>{if(candidate?.ghost){candidate.ghost.remove();candidate.ghost=null;}};
const pointerDown=(e,id)=>{
 if(e.button!==undefined&&e.button!==0)return;
 const nativeControl=e.target.closest('.avatar-box,.quote-text,[data-control]');
 if(nativeControl||e.target.isContentEditable)return;
 const allowNativeClick=!!e.target.closest('.right-blank');
 if(!allowNativeClick)e.preventDefault();
 candidate={id,startX:e.clientX,startY:e.clientY,pointerId:e.pointerId,el:e.currentTarget,clickTarget:e.target,prevented:!allowNativeClick,allowNativeClick,offsetX:0,offsetY:0,ghost:null,target:null,grid:null};clearTimeout(holdTimer);
 holdTimer=setTimeout(()=>{if(!candidate||candidate.id!==id)return;const rect=candidate.el.getBoundingClientRect();candidate.offsetX=candidate.startX-rect.left;candidate.offsetY=candidate.startY-rect.top;
 const ghost=candidate.el.cloneNode(true);ghost.classList.add('drag-ghost');ghost.classList.remove('dragging');ghost.removeAttribute('data-item-id');ghost.querySelectorAll('[data-control]').forEach(n=>n.remove());
 Object.assign(ghost.style,{position:'fixed',left:rect.left+'px',top:rect.top+'px',width:rect.width+'px',height:rect.height+'px',margin:'0',zIndex:'99999',pointerEvents:'none',transform:'scale(1.03)',opacity:'.96',transition:'none'});
 (candidate.el.closest('.desktop')||document.body).appendChild(ghost);candidate.ghost=ghost;candidate.grid=candidate.el.closest('.desktop-grid');editMode.value=true;dragId.value=id;suppressClick=true;try{candidate.el.setPointerCapture(candidate.pointerId);}catch(err){}
 },500);
};
const pointerMove=e=>{
 if(!candidate||candidate.pointerId!==e.pointerId)return;const distance=Math.hypot(e.clientX-candidate.startX,e.clientY-candidate.startY);
 if(!editMode.value&&distance>24){clearTimeout(holdTimer);candidate=null;return;}if(!editMode.value||!dragId.value)return;e.preventDefault();
 if(candidate.ghost){candidate.ghost.style.left=(e.clientX-candidate.offsetX)+'px';candidate.ghost.style.top=(e.clientY-candidate.offsetY)+'px';}
 const grid=candidate.grid;if(!grid)return;const rect=grid.getBoundingClientRect(),cs=getComputedStyle(grid),gapX=parseFloat(cs.columnGap)||8,gapY=parseFloat(cs.rowGap)||12,rowH=parseFloat(cs.gridAutoRows)||70,cellW=(rect.width-gapX*3)/4;
 const ghostRect=candidate.ghost.getBoundingClientRect(),cx=e.clientX-candidate.offsetX+ghostRect.width/2,cy=e.clientY-candidate.offsetY+ghostRect.height/2,z=sizeOf(dragId.value);
 candidate.target={x:Math.max(0,Math.min(4-z.w,Math.floor((cx-rect.left)/(cellW+gapX)))),y:Math.max(0,Math.floor((cy-rect.top)/(rowH+gapY)))};dropCell.value=candidate.target;
};
const placeDragged=(page,id,target)=>{
 const z=sizeOf(id),x=Math.max(0,Math.min(4-z.w,target.x)),y=Math.max(0,target.y);page.positions=page.positions||{};page.positions[id]={x,y};
 const placed=[{x,y,w:z.w,h:z.h}],others=page.ids.filter(k=>k!==id).map(k=>{const p=page.positions[k]||{x:0,y:0},q=sizeOf(k);return {id:k,x:Math.max(0,Math.min(4-q.w,Math.floor(p.x))),y:Math.max(0,Math.floor(p.y)),w:q.w,h:q.h};}).sort((a,b)=>a.y-b.y||a.x-b.x);
 for(const item of others){while(placed.some(p=>overlaps(item,p)))item.y++;page.positions[item.id]={x:item.x,y:item.y};placed.push(item);}
};
const pointerEnd=e=>{
 if(candidate&&e?.pointerId!==undefined&&candidate.pointerId!==e.pointerId)return;
 clearTimeout(holdTimer);
 const wasDragging=!!dragId.value,wasCancelled=e?.type==='pointercancel',clickTarget=candidate?.clickTarget;
 if(wasDragging){
  const page=pages.value.find(p=>p.ids.includes(dragId.value));
  if(page&&candidate?.target)placeDragged(page,dragId.value,candidate.target);
  save();suppressClick=!!candidate?.allowNativeClick;
 }else if(candidate&&!wasCancelled&&e?.type==='pointerup'&&candidate.prevented){
  // Only tiles whose pointerdown we cancelled need a manually dispatched tap.
  tileClick(candidate.id);
 }
 removeDragGhost();candidate=null;dragId.value=null;dragTargetId.value=null;dropCell.value=null;if(!wasDragging)suppressClick=false;
};
const tileClick=id=>{if(suppressClick){suppressClick=false;return;}if(editMode.value){editMode.value=false;dragId.value=null;return;}const x=items.value[id];if(x.component==='app'&&x.route)go(x.route);else if(x.component==='diary')go('/diary');else if(x.component==='image')widgetInput.value?.click();};
const backgroundClick=e=>{if(!editMode.value)return;if(e.target.closest('.desktop-tile')||e.target.closest('.page-toolbar'))return;editMode.value=false;dragId.value=null;};
const avatarClick=()=>{avatarInput.value?.click();};
const widgetClick=()=>{widgetInput.value?.click();};
const quoteClick=()=>{quoteEditing.value=true;};
const onAvatar=e=>{const file=e.target.files?.[0];if(!file)return;const reader=new FileReader();reader.onload=ev=>{avatar.value=ev.target.result;assetService.set('desktop_avatar',ev.target.result);};reader.readAsDataURL(file);e.target.value='';};
const onWidget=e=>{const file=e.target.files?.[0];if(!file)return;const reader=new FileReader();reader.onload=ev=>{const img=new Image();img.onload=async()=>{const canvas=document.createElement('canvas'),scale=Math.min(1,400/Math.max(img.width,img.height));canvas.width=img.width*scale;canvas.height=img.height*scale;canvas.getContext('2d').drawImage(img,0,0,canvas.width,canvas.height);widget.value=canvas.toDataURL('image/jpeg',.7);await assetService.set('desktop_widget',widget.value);};img.onerror=()=>alert('图片加载失败，请重试');img.src=ev.target.result;};reader.readAsDataURL(file);e.target.value='';};
const saveQuote=e=>{quote.value=e.target.innerText.trim();localStorage.setItem('desktop_quote',quote.value);quoteEditing.value=false;};
onMounted(async()=>{
 timer=setInterval(()=>now.value=new Date(),1000);restore();
 const keys=['desktopWallpaper','desktop_avatar','desktop_widget',...['chat','forum','search','date','diary','games','read','gacha','settings','wechat','regex','world'].map(x=>'icon_'+x)];
 for(const key of keys){const old=localStorage.getItem(key);if(old){await assetService.set(key,old);localStorage.removeItem(key);}}
 wallpaper.value=await assetService.get('desktopWallpaper')||'';avatar.value=await assetService.get('desktop_avatar')||'';widget.value=await assetService.get('desktop_widget')||'';quote.value=localStorage.getItem('desktop_quote')||'';
 const icons={};for(const key of ['chat','forum','search','date','diary','games','read','gacha','settings','wechat','regex','world'])icons[key]=await assetService.get('icon_'+key)||'';customIcons.value=icons;
});
onUnmounted(()=>{clearInterval(timer);clearTimeout(holdTimer);clearTimeout(saveTimer);removeDragGhost();});
// ---- 极简矢量图标生成器 ----
const mkIcon = (paths) => ({
  render() {
    return h('svg', { viewBox: '0 0 24 24', fill: 'none', stroke: 'currentColor', 'stroke-width': '1.8', 'stroke-linecap': 'round', 'stroke-linejoin': 'round', class: 'icon-svg' }, paths.map(d => h('path', { d })));
  }
});

// 图标库 (部分复用之前，部分为草图新增)
const MsgIcon = mkIcon(['M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z']);
const ForumIcon = mkIcon(['M17 8h2a2 2 0 012 2v6a2 2 0 01-2 2h-2v4l-4-4H9a1.994 1.994 0 01-1.414-.586m0 0L11 14h4a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2v4l.586-.586z']);
const SearchIcon = mkIcon(['M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z']);
const DateIcon = mkIcon(['M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z']);
const DiaryIcon = mkIcon(['M11 4H4a2 2 0 00-2 2v14a2 2 0 002 2h14a2 2 0 002-2v-7', 'M18.5 2.5a2.121 2.121 0 013 3L12 15l-4 1 1-4 9.5-9.5z']);
const GameIcon = mkIcon(['M21 16V8a2 2 0 00-1-1.73l-7-4a2 2 0 00-2 0l-7 4A2 2 0 003 8v8a2 2 0 001 1.73l7 4a2 2 0 002 0l7-4A2 2 0 0021 16z', 'M3.27 6.96L12 12.01l8.73-5.05', 'M12 22.08V12']);
const ReadIcon = mkIcon(['M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253']);
const GachaIcon = mkIcon(['M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z']);
const SettingsIcon = mkIcon(['M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z', 'M15 12a3 3 0 11-6 0 3 3 0 016 0z']);
const WechatIcon = mkIcon(['M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z']);
const RegexIcon = mkIcon(['M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4']);
const WorldIcon = mkIcon(['M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z']);
const CharIcon = mkIcon(['M6 3.5h12a2 2 0 012 2v15l-4-2-4 2-4-2-4 2v-15a2 2 0 012-2z', 'M9 8h6', 'M9 11.5h4', 'M15.5 13.5a2 2 0 10-4 0 2 2 0 004 0z', 'M10 18a4 4 0 018 0']);
const StyleIcon = mkIcon(['M4 20h16', 'M6 16l8.5-8.5a2.1 2.1 0 013 3L9 19H6v-3z', 'M14 6l4 4', 'M5 7h4', 'M7 5v4']);
const iconMap={chat:MsgIcon,forum:ForumIcon,search:SearchIcon,date:DateIcon,games:GameIcon,read:ReadIcon,gacha:GachaIcon,settings:SettingsIcon,char:CharIcon,style:StyleIcon};
</script>
<style scoped>
.desktop {
  --bg-color: #f5f4ed;
  --card-bg: #faf9f5;
  --accent-color: #d97757;
  --text-main: #5c504d;
  --text-sub: #9e938f;
  --shadow-color: rgba(217, 119, 87, 0.06);

  width: 100%;
  height: 100dvh;
  display: flex;
  flex-direction: column;
  background-color: var(--bg-color);
  color: var(--text-main);
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Helvetica Neue", sans-serif;
  overflow: hidden;
  position: relative;
}

.desktop.theme-nordic {
  --bg-color: #f0f4f8;
  --card-bg: #ffffff;
  --accent-color: #6b8ea5;
  --text-main: #2c3e50;
  --text-sub: #7f8c8d;
  --shadow-color: rgba(107, 142, 165, 0.08);
}

.desktop.theme-data {
  --bg-color: #1e2024;
  --card-bg: #2a2d34;
  --accent-color: #40d1af;
  --text-main: #e0e6ed;
  --text-sub: #8892b0;
  --shadow-color: rgba(0, 0, 0, 0.3);
}

/* 滚动区 */
.content-scroll {
  flex: 1;
  min-height: 0;
  position: relative;
  overflow: hidden;
  box-sizing: border-box;
  /* 如果内容太多超出屏幕，再允许滚动；正常情况下它会刚好撑满 */
  overflow-y: hidden; 
}

.desktop-pages {
  height: 100%;
  display: flex;
  overflow-x: auto;
  overflow-y: hidden;
  scroll-snap-type: x mandatory;
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}
.desktop-pages::-webkit-scrollbar {
  display: none;
}

.desktop-page {
  flex: 0 0 100%;
  min-width: 100%;
  scroll-snap-align: start;
  display: flex;
  flex-direction: column;
  justify-content: space-evenly;
  padding: 0 20px 28px;
  box-sizing: border-box;
}

.desktop-page-secondary {
  justify-content: flex-start;
  align-items: flex-start;
  padding-top: 26px;
  gap: 16px;
}

.page-dots {
  position: absolute;
  left: 50%;
  bottom: 8px;
  display: flex;
  align-items: center;
  gap: 6px;
  transform: translateX(-50%);
  pointer-events: none;
}
.dot {
  width: 6px;
  height: 6px;
  border-radius: 999px;
  background: var(--text-sub);
  opacity: 0.32;
}
.dot.active {
  width: 16px;
  opacity: 0.72;
}

/* 进场动画 */
.animate-enter {
  animation: fadeUp 0.7s cubic-bezier(0.2, 0.8, 0.2, 1) both;
  animation-delay: var(--delay);
}
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(24px); }
  to { opacity: 1; transform: translateY(0); }
}

/* 顶部 Hero 卡片 */
.hero-card {
  background: var(--card-bg);
  border-radius: 24px;
  padding: 20px;
  display: flex;
  align-items: center;
  gap: 16px;
  box-shadow: 0 8px 24px var(--shadow-color);
}
.avatar-box {
  width: 70px;
  height: 70px;
  background: var(--bg-color);
  border-radius: 18px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--text-sub);
}
.info-box {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.clock-time {
  font-size: 26px;
  font-weight: 300;
  color: var(--accent-color);
  line-height: 1.1;
}
.date-row {
  font-size: 13px;
  font-weight: 500;
  color: var(--text-main);
  margin-top: 4px;
}
.quote-text {
  font-size: 12px;
  color: var(--text-sub);
  margin-top: 8px;
  background: rgba(217, 119, 87, 0.05);
  padding: 6px 10px;
  border-radius: 10px;
  display: inline-block;
}

/* 模块排版 */
.module-row {
  display: flex;
  justify-content: center; 
  gap: 16px;
  height: 160px; 
  margin: 10px 0;
}

.avatar-box { cursor: pointer; }
.avatar-img { width: 100%; height: 100%; object-fit: cover; border-radius: 18px; }
.custom-icon { width: 100%; height: 100%; object-fit: cover; border-radius: 16px; }
.widget-img { width: 100%; height: 100%; object-fit: cover; border-radius: 20px; }

/* 四宫格网格 */
.grid-2x2 {
  height: 100%;
  aspect-ratio: 1 / 1; 
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: 1fr 1fr;
  gap: 10px;
}
/* app 单元：图标卡片 + 标签 */
.app-cell {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 4px;
  min-width: 0;
}

/* 独立小卡片：缩小为正方形图标 */
.small-card {
  background: var(--card-bg);
  border-radius: 14px;
  width: 52px;  /* 统一固定大小 */
  height: 52px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 12px var(--shadow-color);
  transition: transform 0.15s;
  overflow: hidden;
  flex-shrink: 0;
}

.small-card:active { transform: scale(0.92); }

.card-label {
  font-size: 11px;
  font-weight: 500;
  color: var(--text-sub);
  width: 100%;
  text-align: center;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis; /* 防止名字太长撑破布局 */
}

/* 独立大卡片 (方形/矩形) */
.large-card {
  height: 100%;
  aspect-ratio: 1 / 1; 
  background: var(--card-bg);
  border-radius: 24px;
  box-shadow: 0 8px 24px var(--shadow-color);
  display: flex;
  flex-direction: column;
  padding: 16px;
  cursor: pointer;
  overflow: hidden;
  position: relative;
}

.char-app-cell {
  width: 72px;
  cursor: pointer;
}
.char-small-card {
  position: relative;
}
.char-icon {
  width: 27px;
  height: 27px;
}
.char-memory-dot {
  position: absolute;
  right: 9px;
  bottom: 9px;
  width: 7px;
  height: 7px;
  border: 2px solid var(--card-bg);
  border-radius: 999px;
  background: var(--accent-color);
}
/* 留白区特殊样式 */
.right-blank {
  align-items: center;
  justify-content: center;
  border: 1px dashed rgba(217, 119, 87, 0.2);
  background: transparent;
  box-shadow: none;
  padding: 0;
  overflow: hidden;
}
.blank-placeholder {
  color: var(--text-sub);
  font-size: 12px;
  letter-spacing: 1px;
}

/* 矩形卡片内部排版 */
.rect-title { font-size: 18px; font-weight: 600; margin-top: auto; }
.rect-sub { font-size: 12px; color: var(--text-sub); margin-top: 4px; }
.large-svg {
  position: absolute;
  top: 16px; right: 16px;
  width: 32px; height: 32px;
  opacity: 0.2;
}

/* SVG 颜色控制 */
.icon-svg {
  width: 24px;
  height: 24px;
  color: var(--accent-color);
}

/* Dock 栏 */
.dock-container {
  position: relative; 
  z-index: 20;
  width: 100%;
  margin-bottom: env(safe-area-inset-bottom); 
}
.dock {
  background: var(--card-bg);
  border-radius: 28px;
  height: 70px;
  display: flex;
  justify-content: space-around;
  align-items: center;
  padding: 0 10px;
  box-shadow: 0 12px 32px var(--shadow-color);
  /* 增加一点毛玻璃效果 */
  background: rgba(250, 249, 245, 0.85);
  backdrop-filter: blur(16px);
}
.desktop.theme-nordic .dock {
  background: rgba(255, 255, 255, 0.85);
}
.desktop.theme-data .dock {
  background: rgba(58, 62, 72, 0.85);
}
.dock-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  cursor: pointer;
}
.dock-item span {
  font-size: 10px;
  font-weight: 600;
  color: var(--text-main);
}

.content-scroll{overflow:hidden}.desktop-pages{overscroll-behavior-x:contain}
.desktop-page{flex:0 0 100%;min-width:100%;min-height:0;overflow-y:auto;justify-content:flex-start;padding:16px 20px 82px;gap:0;scrollbar-width:none}
.desktop-page::-webkit-scrollbar{display:none}
.desktop-grid{position:relative;display:grid;width:100%;min-height:calc(6 * clamp(66px,19vw,84px) + 5 * 12px);grid-template-columns:repeat(4,minmax(0,1fr));grid-auto-rows:clamp(66px,19vw,84px);grid-auto-flow:row;gap:12px 8px;align-content:start}.drop-preview{position:absolute;z-index:3;pointer-events:none;border:2px dashed var(--accent-color);border-radius:16px;background:rgba(217,119,87,.13);}
.desktop,.desktop *{user-select:none!important;-webkit-user-select:none!important;-webkit-touch-callout:none!important;-webkit-user-drag:none!important}.desktop input,.desktop [contenteditable="true"]{user-select:text!important;-webkit-user-select:text!important;-webkit-touch-callout:default!important}.desktop-tile{position:relative;min-width:0;min-height:0;display:flex;align-items:stretch;justify-content:stretch;border-radius:18px;touch-action:none;user-select:none!important;-webkit-user-select:none!important;-webkit-touch-callout:none!important;-webkit-user-drag:none!important}
.desktop-tile>.hero-card,.desktop-tile>.large-card,.desktop-tile>.app-cell{width:100%;height:100%}
.tile-hero .hero-card{box-sizing:border-box;width:100%;height:100%;min-height:0;padding:14px 20px;gap:16px;overflow:hidden}.tile-hero .avatar-box{width:70px;height:70px;flex:0 0 70px;overflow:hidden}.tile-hero .info-box{min-width:0;min-height:0;overflow:hidden}.tile-hero .clock-time{display:block;position:static;font-size:26px;line-height:1.1;white-space:nowrap}.tile-hero .date-row{font-size:13px;line-height:1.2;margin-top:4px;white-space:nowrap}.tile-hero .quote-text{box-sizing:border-box;display:block;max-width:100%;margin-top:8px;padding:6px 10px;font-size:12px;line-height:1.2;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.tile-hero .placeholder-avatar{width:32px;height:32px}
.tile-image .large-card,.tile-diary .large-card{box-sizing:border-box;width:100%;height:100%;min-height:100%;aspect-ratio:auto}
.tile-app .small-card{width:clamp(44px,13vw,56px);height:clamp(44px,13vw,56px)}
.hidden{display:none}.desktop-tile.editing{touch-action:none;cursor:grab}
.desktop-tile.editing .hero-card,.desktop-tile.editing .large-card,.desktop-tile.editing .small-card{animation:tileWiggle .2s ease-in-out infinite alternate}
.desktop-tile.dragging{z-index:2;opacity:.24;transform:none;outline:2px dashed var(--accent-color);outline-offset:3px}.desktop-tile.drop-target{outline:2px solid var(--accent-color);outline-offset:3px}.drag-ghost{box-sizing:border-box;border-radius:18px;box-shadow:0 18px 44px rgba(0,0,0,.24);overflow:hidden;will-change:left,top;}
@keyframes tileWiggle{from{rotate:-1deg}to{rotate:1deg}}
.tile-controls{position:absolute;z-index:4;right:3px;top:3px;display:flex;gap:4px}
.tile-controls button{width:25px;height:25px;border:0;border-radius:50%;background:var(--card-bg);color:var(--text-main);font-size:20px;line-height:20px;box-shadow:0 2px 8px var(--shadow-color)}
.page-toolbar{position:absolute;z-index:15;left:0;right:0;bottom:8px;display:flex;flex-direction:column;align-items:center;gap:8px;pointer-events:none}
.page-dots{position:static;transform:none;pointer-events:auto}.page-dots button{border:0;padding:0;cursor:pointer}
.page-actions{display:flex;gap:8px;pointer-events:auto}.page-actions button{border:0;border-radius:999px;padding:7px 14px;background:var(--card-bg);color:var(--text-main);font-size:12px;box-shadow:0 3px 12px var(--shadow-color)}
.page-actions .delete{color:#b65b52}.empty-hint{margin:36px auto;color:var(--text-sub);font-size:13px;line-height:2;text-align:center}
@media(max-height:700px){.desktop-page{padding-top:10px}.desktop-grid{min-height:calc(6 * clamp(58px,16vw,74px) + 5 * 9px);grid-auto-rows:clamp(58px,16vw,74px);gap:9px 7px}.tile-hero .hero-card{padding:10px 14px;gap:12px}.tile-hero .avatar-box{width:60px;height:60px;flex-basis:60px}}
</style>
