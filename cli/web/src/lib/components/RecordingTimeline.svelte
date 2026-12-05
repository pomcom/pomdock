<script lang="ts">
  import { onDestroy, tick, untrack } from 'svelte';
  import { api } from '../api';
  import { app, setPref } from '../app.svelte';
  import { route, setParams } from '../router.svelte';
  import type { RecordingCommand, RecordingGroup, RecordingShell, ReplayInfo } from '../types';
  import CopyButton from './CopyButton.svelte';
  import Highlight from './Highlight.svelte';
  import Modal from './Modal.svelte';
  import ActionMenu from './ActionMenu.svelte';
  import SessionOutput from './SessionOutput.svelte';
  import SearchField from './SearchField.svelte';
  import StatePanel from './StatePanel.svelte';
  import '../vendor/terminal-themes.css';
  import playerURL from '../vendor/asciinema-player.min.js?url';
  import '../vendor/asciinema-player.css';

  type Player = {dispose:()=>void; seek:(n:number)=>Promise<void>; pause:()=>void; play:()=>void; getCurrentTime:()=>Promise<number>};
  type PlayerFactory = {create:(url:string, target:HTMLElement, options:Record<string,unknown>)=>Player};
  let terminalTheme = $state(app.prefs.replayTheme ?? 'terminal-app-dark');
  const palettes = ['terminal-app-dark','terminal-app-light','asciinema','dracula','monokai','nord','solarized-dark','solarized-light','tango'];
  let commands: RecordingCommand[] = $state([]), shells: RecordingShell[] = $state([]), groups: RecordingGroup[] = $state([]);
  let query = $state(''), regex = $state(false), matchCase = $state(false), archived = $state(untrack(()=>route.params.archived==='1'));
  let loading = $state(true), searching = $state(false), error = $state(''), searchError = $state(''), truncated = $state(false);
  let selected: RecordingCommand | null = $state(null), selectedSub = $state(''), selectedTime = $state(0);
  let info: ReplayInfo | null = $state(null), player: Player | null = null, playerTarget: HTMLDivElement;
  let preparing = $state(false), replayError = $state(''), replayTime = $state<number | null>(null);
  let expandedDays = $state(new Set<string>()), initializedDays = false;
  let paneWidth = $state(app.prefs.timelineWidth ?? 390), dragging = $state(false);
  let host = $state<HTMLDivElement>(null!);
  let follow = $state(false), countAtPause = $state(0), list: HTMLDivElement;
  let outputError = $state('');
  let output = $state(''), outputLoading = $state(false), outputExpanded = $state(true), outputAvailable = $state(true);
  let replayVisible = $state(false), allowLarge: RecordingShell | null = $state(null);
  let loadID = 0, searchID = 0, openID = 0, outputID = 0, disposed = false;
  const day = (ms:number) => new Date(ms).toLocaleDateString('en-CA', {timeZone:'Europe/Berlin'});
  const clock = (ms:number) => new Date(ms).toLocaleTimeString('en-GB', {timeZone:'Europe/Berlin', hour12:false});
  const days = $derived.by(() => {
    const grouped = new Map<string, RecordingCommand[]>();
    for (const c of commands) { const d=day(c.t); if(!grouped.has(d))grouped.set(d,[]);grouped.get(d)!.push(c); }
    return [...grouped];
  });
  const hitCount = $derived(groups.reduce((n,g)=>n+g.hits.length+(g.commandHit?1:0),0));
  const shell = $derived(shells.find(s=>s.sub===selectedSub));
  const newCount = $derived(Math.max(0,commands.length-countAtPause));

  function resetPlayer() { openID++; outputID++; player?.dispose(); player=null; info=null; selected=null; selectedSub=''; output=''; outputError=''; outputLoading=false; preparing=false; replayVisible=false; replayTime=null; replayError=''; allowLarge=null; }
  async function refresh() {
    const id=++loadID, name=app.engagement, scope=archived;
    if (!name) { loading=false; return; }
    try {
      const data=await api.recordingTimeline(name,scope);
      if (disposed || id!==loadID || name!==app.engagement || scope!==archived) return;
      if(loading)countAtPause=data.commands.length;
      commands=data.commands; shells=data.shells; error='';
      if (!initializedDays && commands.length) { expandedDays=new Set([day(commands.at(-1)!.t)]); initializedDays=true; }
      if (follow) { countAtPause=commands.length; await tick(); if(list)list.scrollTop=list.scrollHeight; }
    } catch(e) { if(id===loadID)error=(e as Error).message; }
    finally { if(id===loadID)loading=false; }
  }
  $effect(()=>{
    const name=app.engagement, scope=archived;
    commands=[]; shells=[]; groups=[]; initializedDays=false; expandedDays=new Set(); loading=true;
    query=untrack(()=>route.params.q??''); searchError=''; countAtPause=0; follow=false; resetPlayer();
    void refresh();
    const timer=setInterval(()=>document.visibilityState==='visible'&&refresh(),4000);
    return()=>clearInterval(timer);
  });
  $effect(()=>{
    const q=query, re=regex, cs=matchCase, name=app.engagement, scope=archived;
    const id=++searchID;
    if(!q.trim()){groups=[];searchError='';searching=false;return;}
    searching=true;
    const controller=new AbortController();
    const timer=setTimeout(async()=>{
      try {
        const result=await api.recordingSearch(name,q,re,cs,scope,controller.signal);
        if(disposed||id!==searchID)return;
        groups=result.groups;truncated=result.truncated;searchError=result.error??'';
      }catch(e){if(id===searchID)searchError=(e as Error).message;}
      finally{if(id===searchID)searching=false;}
    },250);
    return()=>{clearTimeout(timer);controller.abort();};
  });
  function toggleDay(d:string){const next=new Set(expandedDays);next.has(d)?next.delete(d):next.add(d);expandedDays=next;}
  function factory():Promise<PlayerFactory>{
    const current=(window as unknown as {AsciinemaPlayer?:PlayerFactory}).AsciinemaPlayer;
    if(current)return Promise.resolve(current);
    return new Promise((resolve,reject)=>{
      const script=document.createElement('script');script.src=playerURL;
      script.onload=()=>resolve((window as unknown as {AsciinemaPlayer:PlayerFactory}).AsciinemaPlayer);
      script.onerror=()=>{script.remove();reject(new Error('Could not load the locally bundled replay player.'));};
      document.head.append(script);
    });
  }
  function castAt(data:ReplayInfo,ms:number){
    const table=data.table;if(!table.length)return 0;
    let i=0;while(i+1<table.length&&table[i+1][1]<=ms)i++;
    let t=table[i][0]+(ms-table[i][1])/1000;
    if(i+1<table.length)t=Math.min(t,table[i+1][0]);return Math.max(0,t);
  }
  function realAt(data:ReplayInfo,t:number){
    const table=data.table;if(!table.length)return null;
    let i=0;while(i+1<table.length&&table[i+1][0]<=t)i++;
    return table[i][1]+(t-table[i][0])*1000;
  }
  async function open(sub:string,time:number,command:RecordingCommand|null=null){
    // Text is the primary reading surface. Only unbounded output needs a terminal replay.
    resetPlayer();
    selected=command; selectedSub=sub; selectedTime=time; outputExpanded=true;
    if(command) await loadOutput();
    else await openReplay();
  }
  async function openReplay(allowed=false){
    const sub=selectedSub,time=selectedTime;
    if(!sub)return;
    const candidate=shells.find(s=>s.sub===sub);
    if(candidate?.big&&!allowed&&!info){allowLarge=candidate;return;}
    const id=++openID,name=app.engagement,scope=archived;
    replayVisible=true;replayError='';preparing=true;
    await tick();
    if(disposed||id!==openID||name!==app.engagement||scope!==archived)return;
    try{
      const data=await api.replayInfo(name,sub,scope);
      if(disposed||id!==openID||name!==app.engagement||scope!==archived)return;
      if(!player||info?.sub!==sub||info?.revision!==data.revision){
        const library=await factory();
        if(disposed||id!==openID||name!==app.engagement||scope!==archived)return;
        player?.dispose();playerTarget.replaceChildren();
        info=data;
        player=library.create(api.replayURL(name,sub,scope),playerTarget,{
          markers:data.markers,theme:terminalTheme,
          preload:true,startAt:castAt(data,time)+.001,fit:'both',terminalFontFamily:'ui-monospace, Menlo, monospace',
        });
      }
      if(id!==openID||!player||!info)return;
      const active=player;
      await active.seek(castAt(info,time)+.001);if(id!==openID||active!==player)return;
      active.pause();replayTime=time;
      await tick();
      if(disposed||id!==openID||active!==player)return;
      playerTarget.scrollIntoView({block:'nearest'});playerTarget.querySelector<HTMLElement>('[tabindex]')?.focus({preventScroll:true});
    }catch(e){if(id===openID)replayError=(e as Error).message;}
    finally{if(id===openID)preparing=false;}
  }
  async function changePalette(theme:string){
    terminalTheme=theme;setPref('replayTheme',theme);
    if(!player||!info||!selectedSub)return;
    const old=player,data=info,id=++openID,name=app.engagement,sub=selectedSub,scope=archived;
    preparing=true;replayError='';
    try{
      const position=await old.getCurrentTime();
      if(disposed||id!==openID||player!==old)return;
      const library=await factory();if(disposed||id!==openID||player!==old)return;
      old.dispose();player=null;playerTarget.replaceChildren();
      const next=library.create(api.replayURL(name,sub,scope),playerTarget,{markers:data.markers,theme,preload:true,startAt:position,fit:'both',terminalFontFamily:'ui-monospace, Menlo, monospace'});
      player=next;
      await next.seek(position);
      if(disposed||id!==openID||player!==next)return;
      next.pause();
    }catch(e){if(id===openID&&!disposed)replayError=(e as Error).message;}
    finally{if(id===openID&&!disposed)preparing=false;}
  }
  async function loadOutput(){
    if(!selected)return;
    const id=++outputID,command=selected,name=app.engagement;outputLoading=true;outputError='';
    try{
      const recording=await api.session(name,command.sessionId??command.sub,archived);
      if(disposed||id!==outputID||selected?.id!==command.id||name!==app.engagement)return;
      const entry=recording.entries?.find(e=>e.id===command.id);
      if(!entry)throw new Error('This command is no longer available. Refresh the timeline.');
      outputAvailable=entry.output!=null;output=entry.output??'';
    }catch(e){if(id===outputID)outputError=(e as Error).message;}
    finally{if(id===outputID)outputLoading=false;}
  }
  function readPosition(){if(!list)return;if(list.scrollTop+list.clientHeight<list.scrollHeight-40&&follow){follow=false;countAtPause=commands.length;}}
  async function resume(){if(commands.length)expandedDays=new Set([...expandedDays,day(commands.at(-1)!.t)]);follow=true;countAtPause=commands.length;await tick();if(list)list.scrollTop=list.scrollHeight;}
  function resize(event:PointerEvent){(event.currentTarget as HTMLElement).setPointerCapture(event.pointerId);dragging=true;}
  function move(event:PointerEvent){if(dragging){paneWidth=Math.min(Math.max(event.clientX-host.getBoundingClientRect().left,260),Math.max(260,host.clientWidth-380));}}
  function saveWidth(){if(dragging){dragging=false;setPref('timelineWidth',paneWidth);}}
  function keyResize(e:KeyboardEvent){if(e.key==='ArrowLeft'||e.key==='ArrowRight'){e.preventDefault();paneWidth=Math.max(260,Math.min(host.clientWidth-380,paneWidth+(e.key==='ArrowRight'?24:-24)));setPref('timelineWidth',paneWidth);}}
  async function shortcuts(e:KeyboardEvent){
    if(e.ctrlKey||e.metaKey||e.altKey||(e.target as HTMLElement)?.closest('input,textarea,select,button,[role=separator]'))return;
    if(!player||!info)return;
    if(e.key==='n'||e.key==='p'){
      e.preventDefault();const active=player,data=info,id=openID;
      try{
        const t=await active.getCurrentTime();
        if(disposed||id!==openID||player!==active)return;
        const times=data.markers.map(m=>m[0]);
        const next=e.key==='n'?times.find(x=>x>t+.01):[...times].reverse().find(x=>x<t-.01);
        if(next!==undefined){await active.seek(next);if(!disposed&&id===openID&&player===active)active.pause();}
      }catch(error){if(!disposed&&id===openID&&player===active)replayError=(error as Error).message;}
    }
  }
  const timeTimer=setInterval(async()=>{if(player&&info){const p=player;try{const t=await p.getCurrentTime();if(p===player&&info)replayTime=realAt(info,t);}catch{ /* disposed player */ }}},200);
  onDestroy(()=>{disposed=true;loadID++;searchID++;openID++;outputID++;clearInterval(timeTimer);player?.dispose();});
</script>
<svelte:window onkeydown={shortcuts}/>
<div class="timeline" bind:this={host} class:dragging style={`--timeline-width:${paneWidth}px`}>
  <aside aria-label="Engagement command timeline">
    <div class="timeline-tools">
      <div class="scope"><strong>All shells</strong><span class="grow"></span><button class="sm ghost" aria-label="Refresh command timeline" onclick={refresh}>Refresh</button></div>
      <div class="scope"><button class="sm" aria-pressed={!archived} onclick={()=>archived=false}>Current recordings</button><button class="sm" aria-pressed={archived} onclick={()=>archived=true}>Archived recordings</button></div>
      <SearchField id="recording-search" label="Search commands and terminal output" placeholder="Search this engagement…" bind:value={query} />
      <div class="scope"><label><input type="checkbox" bind:checked={regex}/> Regex</label><label><input type="checkbox" bind:checked={matchCase}/> Match case</label></div>
      <p class="status" role="status">{#if loading}Loading command index…{:else if searching}Searching…{:else if query}{hitCount} hits{truncated?' · results limited':''}{:else}{commands.length} commands · {shells.filter(s=>!s.background).length} shells{/if}</p>
      {#if searchError}<p class="error" role="alert">{searchError}</p>{/if}
    </div>
    <div class="timeline-list" bind:this={list} onscroll={readPosition}>
      {#if error}<StatePanel kind="error" title="Could not load commands" message={error}><button onclick={refresh}>Retry</button></StatePanel>
      {:else if !loading && !query && !commands.length}<StatePanel kind="empty" title="No indexed commands yet" message="Existing captures are available in Recordings & edits."><button onclick={()=>setParams({mode:'recordings'})}>Browse recordings</button></StatePanel>
      {:else if query}
        {#if !searching&&!searchError&&!groups.length}<StatePanel kind="empty" title="No matching commands or output" />{/if}
        {#each groups as group, gi (`${group.sub}-${gi}`)}
          <div class="search-group">
            {#if group.command}{@const c=group.command}<button class="timeline-command" class:chosen={selected?.id===c.id} onclick={()=>open(c.sub,c.t,c)}><span class="command-meta">{clock(c.t)} · {c.label}{#if c.tag} · {c.tag}{/if}{#if c.exit!==null&&c.exit!==0}<span class="failed">Exit {c.exit}</span>{/if}</span><code><Highlight text={c.cmd} q={regex?'':query}/></code></button>{:else}<p class="command-meta orphan">{group.label} · outside indexed command</p>{/if}
            {#each group.hits as hit, hi}<button class="search-hit" aria-label={`View search result ${gi+1}.${hi+1}`} onclick={()=>open(group.sub,hit.t,group.command)}><time>{clock(hit.t)}</time><code><Highlight text={hit.text} q={regex?'':query}/></code>{#if hit.screen}<span class="screen-tag">Screen</span>{/if}</button>{/each}
          </div>
        {/each}
      {:else}
        {#each days as [date, items] (date)}
          <section class="day-group"><button class="day-title" aria-expanded={expandedDays.has(date)} onclick={()=>toggleDay(date)}>{expandedDays.has(date)?'▾':'▸'} {date}<span>{items.length} commands</span></button>
            {#if expandedDays.has(date)}{#each items as c (c.id)}<button class="timeline-command" class:chosen={selected?.id===c.id} aria-label={`View output for ${c.cmd}`} onclick={()=>open(c.sub,c.t,c)}><span class="command-meta"><time>{clock(c.t)}</time><span>{c.label}</span>{#if c.tag}<span>{c.tag}</span>{/if}{#if c.exit===null}<span>Completion unknown</span>{:else if c.exit!==0}<span class="failed">Exit {c.exit}</span>{/if}</span><code>{c.cmd}</code></button>{/each}{/if}
          </section>
        {/each}
      {/if}
    </div>
    <div class="follow-bar"><span>{follow?'Following command list':newCount?`${newCount} new commands`:'Command list paused'}</span><button class="sm ghost" onclick={()=>follow?(follow=false,countAtPause=commands.length):resume()}>{follow?'Pause following':'Resume following'}</button></div>
  </aside>
  <!-- svelte-ignore a11y_no_noninteractive_tabindex, a11y_no_noninteractive_element_interactions -->
  <div class="timeline-divider" role="separator" aria-label="Resize command timeline" aria-orientation="vertical" aria-valuemin={260} aria-valuemax={Math.max(260,(host?.clientWidth??1000)-380)} aria-valuenow={paneWidth} tabindex="0" onpointerdown={resize} onpointermove={move} onpointerup={saveWidth} onpointercancel={saveWidth} onkeydown={keyResize}></div>
  <main aria-label="Recorded commands and output">
    {#if selected || selectedSub}
      <div class="replay-header"><div><h1>{selected ? 'Command output' : 'Terminal replay'}</h1><span class="shell-id">{shell?.label??selected?.label??selectedSub}</span></div><div class="viewer-actions">{#if selected && shell}<button class="sm" disabled={preparing} onclick={()=>openReplay()}>Replay terminal</button>{/if}{#if selected}<button class="sm ghost" onclick={()=>setParams({mode:'recordings',id:selected!.sessionId??selected!.sub,archived:archived?'1':''})}>Edit recording</button>{/if}</div></div>
      {#if selected}
        <section class="selected-command" aria-label="Recorded command">
          <div class="command-context"><time>{day(selected.t)} · {clock(selected.t)}</time><span>{selected.exit===null?'Completion unknown':`Exit ${selected.exit}`}</span>{#if selected.edited}<span>Edited</span>{/if}</div>
          <div class="command-line"><span class="prompt" aria-hidden="true">❯</span><code>{selected.cmd}</code><CopyButton text={selected.cmd} title="Copy recorded command"/></div>
          <div class="command-context cwd"><code>{selected.cwd||'Working directory unavailable'}</code></div>
        </section>
        <section class="command-output" aria-label="Complete command output" aria-busy={outputLoading}>
          {#if outputLoading}<StatePanel kind="loading" title="Loading output…" />
          {:else if outputError}<StatePanel kind="error" title="Could not load output" message={outputError}><button class="sm" onclick={loadOutput}>Retry</button></StatePanel>
          {:else if !outputAvailable}<StatePanel kind="empty" title="Output unavailable in this recording" />
          {:else if !output}<div class="output-empty"><strong>Output</strong><span>No output captured</span><CopyButton text={output} title="Copy complete command output" /></div>
          {:else}{#key selected.id}<SessionOutput text={output} expanded={outputExpanded} onToggle={()=>outputExpanded=!outputExpanded} onFind={()=>{}} query={regex?'':query} copyTitle="Copy complete command output" />{/key}{/if}
        </section>
      {/if}
    {:else}<StatePanel kind="empty" title="Select a command" message="Read its complete output, copy it, or replay the recorded terminal." />{/if}
    {#if replayVisible}
      <section class="replay-section" aria-label="Terminal replay">
        <div class="replay-heading"><strong>Terminal replay</strong>{#if replayTime!==null}<time>{day(replayTime)} · {clock(replayTime)} Berlin</time>{/if}<ActionMenu label="Replay colors">{#each palettes as palette}<button role="menuitemradio" aria-checked={terminalTheme===palette} onclick={()=>changePalette(palette)}>{terminalTheme===palette?'✓ ':''}{palette.replaceAll('-',' ')}</button>{/each}</ActionMenu></div>
        {#if replayError}<StatePanel kind="error" title="Could not prepare replay" message={replayError}><button class="sm" onclick={()=>openReplay()}>Retry replay</button></StatePanel>{/if}
        {#if preparing}<div role="status" class="status">Preparing recording…</div>{/if}
      </section>
    {/if}
    <div class="player" bind:this={playerTarget} class:opened={replayVisible&&!!info}></div>
    {#if replayVisible}<p class="replay-help">Recorded playback · <kbd>Space</kbd> play/pause · <kbd>←</kbd> <kbd>→</kbd> 5 seconds · <kbd>n</kbd> <kbd>p</kbd> next/previous command · full-screen search uses the final screen snapshot</p>{/if}
  </main>
</div>
{#if allowLarge}<Modal title="Open large recording?" onclose={()=>allowLarge=null}><p>This recording is {(allowLarge.bytes/1048576).toFixed(0)} MiB. Preparing it may take a while.</p><button onclick={()=>{allowLarge=null;openReplay(true);}}>Prepare recording</button></Modal>{/if}
<style>
 .timeline { height:100%; min-height:0; display:grid; grid-template-columns:minmax(260px,var(--timeline-width)) 8px minmax(0,1fr); padding:0 20px 20px; gap:0; }
 aside { min-width:0; min-height:0; display:flex; flex-direction:column; background:var(--pd-surface); border-radius:10px; overflow:hidden; }
 .timeline-tools { padding:16px; background:var(--pd-surface); }
 .scope { display:flex; align-items:center; gap:8px; margin-bottom:12px; flex-wrap:wrap; }
 .scope>strong { font-size:.875rem; }.scope button { border-color:transparent; background:var(--pd-bg); flex:1; }
 .scope button.ghost { flex:none; background:transparent; }.scope button[aria-pressed=true] { background:var(--pd-selected); color:var(--pd-text); }
 .scope label { display:flex; align-items:center; gap:6px; }.scope:has(label) { margin-top:12px; margin-bottom:8px; gap:16px; }
 label,.status,.command-meta,.follow-bar,.replay-help,.shell-id { font-size:.8125rem; color:var(--pd-text-muted); }
 .status { margin:4px 0 0; }.error { color:var(--pd-danger); padding:8px 0; }
 .timeline-list { flex:1; min-height:0; overflow:auto; overflow-anchor:none; padding:0 8px 8px; }
 .day-title { position:sticky; top:0; z-index:1; border:0; background:var(--pd-surface); width:100%; display:flex; gap:8px; justify-content:flex-start; padding:8px; font-size:.8125rem; font-weight:600; }
 .day-title span { margin-left:auto; font-size:.8125rem; font-weight:400; color:var(--pd-text-muted); }
 .timeline-command { display:block; text-align:left; width:100%; min-height:60px; padding:10px 12px; margin:2px 0; border:0; border-radius:10px; background:transparent; }
 .timeline-command:hover,.search-hit:hover { background:var(--pd-hover); }.timeline-command.chosen { background:var(--pd-selected); color:var(--pd-text); }
 .command-meta { display:flex; flex-wrap:wrap; gap:4px 8px; margin-bottom:5px; font-variant-numeric:tabular-nums; }.failed { color:var(--pd-danger); }
 .timeline-command code,.search-hit code { white-space:pre-wrap; overflow-wrap:anywhere; font-size:.8125rem; line-height:1.55; background:transparent; padding:0; color:var(--pd-text); }
 .timeline-command.chosen .command-meta { color:var(--pd-text-muted); }
 .search-group { padding-bottom:8px; }.search-hit { width:100%; display:flex; text-align:left; align-items:baseline; gap:8px; padding:8px 12px; border:0; border-radius:10px; background:var(--pd-bg); margin-top:4px; }.search-hit time,.screen-tag { font-size:.75rem; color:var(--pd-text-muted); }.search-hit code { min-width:0; }.orphan { padding:8px 12px; }
 .follow-bar { display:flex; align-items:center; flex-wrap:wrap; justify-content:space-between; gap:4px; padding:8px 12px; background:var(--pd-bg); }
 .timeline-divider { cursor:col-resize; touch-action:none; border-radius:10px; margin-inline:2px; }.timeline-divider:hover { background:var(--pd-hover); }.dragging { user-select:none; }
 main { min-width:0; min-height:0; overflow:auto; position:relative; display:flex; flex-direction:column; padding:20px; gap:20px; background:var(--pd-surface); border-radius:10px; }
 .replay-header { display:flex; align-items:center; flex-wrap:wrap; gap:12px; }.replay-header>div { min-width:0; }h1 { margin:0; font-size:1.25rem; font-weight:650; letter-spacing:-.02em; }.shell-id { display:block; overflow-wrap:anywhere; margin-top:4px; }.viewer-actions { margin-left:auto; display:flex; flex-wrap:wrap; gap:8px; }
 .selected-command { padding:16px; border-radius:10px; background:var(--pd-command); }
 .command-line { display:flex; align-items:flex-start; gap:10px; margin:8px 0; }.command-line>code { flex:1; min-width:0; white-space:pre-wrap; overflow-wrap:anywhere; font-size:.9375rem; line-height:1.6; font-weight:600; padding:5px 0; background:transparent; color:var(--pd-text); }.prompt { color:var(--pd-accent); font:600 1rem/1.6 var(--pd-mono); padding-top:5px; user-select:none; }
 .command-context { display:flex; align-items:center; gap:8px 16px; flex-wrap:wrap; font-size:.8125rem; color:var(--pd-text-muted); font-variant-numeric:tabular-nums; }.command-context code { background:transparent; padding:0; font-size:.8125rem; color:inherit; }.cwd { overflow-wrap:anywhere; }
 .command-output { min-width:0; background:var(--pd-terminal); border-radius:10px; padding:16px; }.output-empty { display:flex; flex-wrap:wrap; align-items:center; gap:12px; font-size:.8125rem; }.output-empty>span { flex:1; color:var(--pd-text-muted); }
 .replay-section { margin-top:4px; }.replay-heading { display:flex; align-items:center; gap:8px; flex-wrap:wrap; font-size:.875rem; }.replay-heading time { color:var(--pd-text-muted); font-size:.8125rem; margin-left:auto; font-variant-numeric:tabular-nums; }
 .player { flex:1 0 300px; min-height:300px; min-width:0; display:flex; overflow:hidden; background:var(--pd-terminal); border-radius:10px; }.player:not(.opened) { display:none; }.player :global(>*) { flex:1; min-width:0; }.player :global(.ap-overlay-start) { display:none; }
 .replay-help { margin:0; line-height:1.7; }kbd { font:inherit; border:0; background:var(--pd-bg); border-radius:4px; padding:1px 5px; }
 :global([data-density=compact]) .timeline-command { padding-block:8px; min-height:48px; }:global([data-density=compact]) .timeline-tools { padding:12px; }:global([data-density=compact]) main { padding:16px; gap:16px; }
 @media(max-width:1100px) { .timeline { padding-inline:12px; padding-bottom:12px; }main { padding:16px; } }
 @media(max-width:900px) { .timeline { grid-template-columns:minmax(0,1fr); grid-template-rows:minmax(220px,42%) minmax(0,1fr); gap:8px; padding-inline:12px; }.timeline-divider { display:none; }main { padding:16px; }.replay-help { font-size:.75rem; } }
 @media(max-width:480px) { .timeline { padding:0 8px 8px; }main { padding:12px; }.selected-command,.command-output { padding:12px; }.viewer-actions { margin-left:0; }.command-line { gap:6px; } }
</style>
