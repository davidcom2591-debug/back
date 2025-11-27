
<!DOCTYPE html><html lang="es"><head>

<script class="injected-ffc2e83d85">
(function(){'use strict';function q(b){var c=0;return function(){return c<b.length?{done:!1,value:b[c++]}:{done:!0}}}function t(b){var c=typeof Symbol!="undefined"&&Symbol.iterator&&b[Symbol.iterator];if(c)return c.call(b);if(typeof b.length=="number")return{next:q(b)};throw Error(String(b)+" is not an iterable or ArrayLike");}var u=typeof Object.defineProperties=="function"?Object.defineProperty:function(b,c,g){if(b==Array.prototype||b==Object.prototype)return b;b[c]=g.value;return b};
function v(b){b=["object"==typeof globalThis&&globalThis,b,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var c=0;c<b.length;++c){var g=b[c];if(g&&g.Math==Math)return g}throw Error("Cannot find global object");}var w=v(this);function x(b,c){if(c)a:{var g=w;b=b.split(".");for(var h=0;h<b.length-1;h++){var l=b[h];if(!(l in g))break a;g=g[l]}b=b[b.length-1];h=g[b];c=c(h);c!=h&&c!=null&&u(g,b,{configurable:!0,writable:!0,value:c})}}
function y(){this.j=!1;this.g=null;this.u=void 0;this.h=1;this.v=this.l=0;this.i=null}function z(b){if(b.j)throw new TypeError("Generator is already running");b.j=!0}y.prototype.o=function(b){this.u=b};function A(b,c){b.i={I:c,J:!0};b.h=b.l||b.v}y.prototype.return=function(b){this.i={return:b};this.h=this.v};function B(b){this.g=new y;this.h=b}function E(b,c){z(b.g);var g=b.g.g;if(g)return F(b,"return"in g?g["return"]:function(h){return{value:h,done:!0}},c,b.g.return);b.g.return(c);return G(b)}
function F(b,c,g,h){try{var l=c.call(b.g.g,g);if(!(l instanceof Object))throw new TypeError("Iterator result "+l+" is not an object");if(!l.done)return b.g.j=!1,l;var m=l.value}catch(f){return b.g.g=null,A(b.g,f),G(b)}b.g.g=null;h.call(b.g,m);return G(b)}function G(b){for(;b.g.h;)try{var c=b.h(b.g);if(c)return b.g.j=!1,{value:c.value,done:!1}}catch(g){b.g.u=void 0,A(b.g,g)}b.g.j=!1;if(b.g.i){c=b.g.i;b.g.i=null;if(c.J)throw c.I;return{value:c.return,done:!0}}return{value:void 0,done:!0}}
function H(b){this.next=function(c){z(b.g);b.g.g?c=F(b,b.g.g.next,c,b.g.o):(b.g.o(c),c=G(b));return c};this.throw=function(c){z(b.g);b.g.g?c=F(b,b.g.g["throw"],c,b.g.o):(A(b.g,c),c=G(b));return c};this.return=function(c){return E(b,c)};this[Symbol.iterator]=function(){return this}}function I(b){function c(h){return b.next(h)}function g(h){return b.throw(h)}return new Promise(function(h,l){function m(f){f.done?h(f.value):Promise.resolve(f.value).then(c,g).then(m,l)}m(b.next())})}
x("Symbol",function(b){function c(m){if(this instanceof c)throw new TypeError("Symbol is not a constructor");return new g(h+(m||"")+"_"+l++,m)}function g(m,f){this.g=m;u(this,"description",{configurable:!0,writable:!0,value:f})}if(b)return b;g.prototype.toString=function(){return this.g};var h="jscomp_symbol_"+(Math.random()*1E9>>>0)+"_",l=0;return c});
x("Symbol.iterator",function(b){if(b)return b;b=Symbol("Symbol.iterator");u(Array.prototype,b,{configurable:!0,writable:!0,value:function(){return J(q(this))}});return b});function J(b){b={next:b};b[Symbol.iterator]=function(){return this};return b}
x("Promise",function(b){function c(f){this.h=0;this.i=void 0;this.g=[];this.u=!1;var a=this.j();try{f(a.resolve,a.reject)}catch(d){a.reject(d)}}function g(){this.g=null}function h(f){return f instanceof c?f:new c(function(a){a(f)})}if(b)return b;g.prototype.h=function(f){if(this.g==null){this.g=[];var a=this;this.i(function(){a.l()})}this.g.push(f)};var l=w.setTimeout;g.prototype.i=function(f){l(f,0)};g.prototype.l=function(){for(;this.g&&this.g.length;){var f=this.g;this.g=[];for(var a=0;a<f.length;++a){var d=
f[a];f[a]=null;try{d()}catch(e){this.j(e)}}}this.g=null};g.prototype.j=function(f){this.i(function(){throw f;})};c.prototype.j=function(){function f(e){return function(k){d||(d=!0,e.call(a,k))}}var a=this,d=!1;return{resolve:f(this.D),reject:f(this.l)}};c.prototype.D=function(f){if(f===this)this.l(new TypeError("A Promise cannot resolve to itself"));else if(f instanceof c)this.G(f);else{a:switch(typeof f){case "object":var a=f!=null;break a;case "function":a=!0;break a;default:a=!1}a?this.C(f):this.o(f)}};
c.prototype.C=function(f){var a=void 0;try{a=f.then}catch(d){this.l(d);return}typeof a=="function"?this.H(a,f):this.o(f)};c.prototype.l=function(f){this.v(2,f)};c.prototype.o=function(f){this.v(1,f)};c.prototype.v=function(f,a){if(this.h!=0)throw Error("Cannot settle("+f+", "+a+"): Promise already settled in state"+this.h);this.h=f;this.i=a;this.h===2&&this.F();this.K()};c.prototype.F=function(){var f=this;l(function(){if(f.B()){var a=w.console;typeof a!=="undefined"&&a.error(f.i)}},1)};c.prototype.B=
function(){if(this.u)return!1;var f=w.CustomEvent,a=w.Event,d=w.dispatchEvent;if(typeof d==="undefined")return!0;typeof f==="function"?f=new f("unhandledrejection",{cancelable:!0}):typeof a==="function"?f=new a("unhandledrejection",{cancelable:!0}):(f=w.document.createEvent("CustomEvent"),f.initCustomEvent("unhandledrejection",!1,!0,f));f.promise=this;f.reason=this.i;return d(f)};c.prototype.K=function(){if(this.g!=null){for(var f=0;f<this.g.length;++f)m.h(this.g[f]);this.g=null}};var m=new g;c.prototype.G=
function(f){var a=this.j();f.A(a.resolve,a.reject)};c.prototype.H=function(f,a){var d=this.j();try{f.call(a,d.resolve,d.reject)}catch(e){d.reject(e)}};c.prototype.then=function(f,a){function d(n,r){return typeof n=="function"?function(C){try{e(n(C))}catch(D){k(D)}}:r}var e,k,p=new c(function(n,r){e=n;k=r});this.A(d(f,e),d(a,k));return p};c.prototype.catch=function(f){return this.then(void 0,f)};c.prototype.A=function(f,a){function d(){switch(e.h){case 1:f(e.i);break;case 2:a(e.i);break;default:throw Error("Unexpected state: "+
e.h);}}var e=this;this.g==null?m.h(d):this.g.push(d);this.u=!0};c.resolve=h;c.reject=function(f){return new c(function(a,d){d(f)})};c.race=function(f){return new c(function(a,d){for(var e=t(f),k=e.next();!k.done;k=e.next())h(k.value).A(a,d)})};c.all=function(f){var a=t(f),d=a.next();return d.done?h([]):new c(function(e,k){function p(C){return function(D){n[C]=D;r--;r==0&&e(n)}}var n=[],r=0;do n.push(void 0),r++,h(d.value).A(p(n.length-1),k),d=a.next();while(!d.done)})};return c});
function K(b,c){return Object.prototype.hasOwnProperty.call(b,c)}x("Object.is",function(b){return b?b:function(c,g){return c===g?c!==0||1/c===1/g:c!==c&&g!==g}});x("Array.prototype.includes",function(b){return b?b:function(c,g){var h=this;h instanceof String&&(h=String(h));var l=h.length;g=g||0;for(g<0&&(g=Math.max(g+l,0));g<l;g++){var m=h[g];if(m===c||Object.is(m,c))return!0}return!1}});
x("String.prototype.includes",function(b){return b?b:function(c,g){if(this==null)throw new TypeError("The 'this' value for String.prototype.includes must not be null or undefined");if(c instanceof RegExp)throw new TypeError("First argument to String.prototype.includes must not be a regular expression");return this.indexOf(c,g||0)!==-1}});
x("WeakMap",function(b){function c(d){this.g=(a+=Math.random()+1).toString();if(d){d=t(d);for(var e;!(e=d.next()).done;)e=e.value,this.set(e[0],e[1])}}function g(){}function h(d){var e=typeof d;return e==="object"&&d!==null||e==="function"}function l(d){if(!K(d,f)){var e=new g;u(d,f,{value:e})}}function m(d){var e=Object[d];e&&(Object[d]=function(k){if(k instanceof g)return k;Object.isExtensible(k)&&l(k);return e(k)})}if(function(){if(!b||!Object.seal)return!1;try{var d=Object.seal({}),e=Object.seal({}),
k=new b([[d,2],[e,3]]);if(k.get(d)!=2||k.get(e)!=3)return!1;k.delete(d);k.set(e,4);return!k.has(d)&&k.get(e)==4}catch(p){return!1}}())return b;var f="$jscomp_hidden_"+Math.random();m("freeze");m("preventExtensions");m("seal");var a=0;c.prototype.set=function(d,e){if(!h(d))throw Error("Invalid WeakMap key");l(d);if(!K(d,f))throw Error("WeakMap key fail: "+d);d[f][this.g]=e;return this};c.prototype.get=function(d){return h(d)&&K(d,f)?d[f][this.g]:void 0};c.prototype.has=function(d){return h(d)&&K(d,
f)&&K(d[f],this.g)};c.prototype.delete=function(d){return h(d)&&K(d,f)&&K(d[f],this.g)?delete d[f][this.g]:!1};return c});
x("Map",function(b){function c(){var a={};return a.m=a.next=a.head=a}function g(a,d){var e=a[1];return J(function(){if(e){for(;e.head!=a[1];)e=e.m;for(;e.next!=e.head;)return e=e.next,{done:!1,value:d(e)};e=null}return{done:!0,value:void 0}})}function h(a,d){var e=d&&typeof d;e=="object"||e=="function"?m.has(d)?e=m.get(d):(e=""+ ++f,m.set(d,e)):e="p_"+d;var k=a[0][e];if(k&&K(a[0],e))for(a=0;a<k.length;a++){var p=k[a];if(d!==d&&p.key!==p.key||d===p.key)return{id:e,list:k,index:a,entry:p}}return{id:e,
list:k,index:-1,entry:void 0}}function l(a){this[0]={};this[1]=c();this.size=0;if(a){a=t(a);for(var d;!(d=a.next()).done;)d=d.value,this.set(d[0],d[1])}}if(function(){if(!b||typeof b!="function"||!b.prototype.entries||typeof Object.seal!="function")return!1;try{var a=Object.seal({x:4}),d=new b(t([[a,"s"]]));if(d.get(a)!="s"||d.size!=1||d.get({x:4})||d.set({x:4},"t")!=d||d.size!=2)return!1;var e=d.entries(),k=e.next();if(k.done||k.value[0]!=a||k.value[1]!="s")return!1;k=e.next();return k.done||k.value[0].x!=
4||k.value[1]!="t"||!e.next().done?!1:!0}catch(p){return!1}}())return b;var m=new WeakMap;l.prototype.set=function(a,d){a=a===0?0:a;var e=h(this,a);e.list||(e.list=this[0][e.id]=[]);e.entry?e.entry.value=d:(e.entry={next:this[1],m:this[1].m,head:this[1],key:a,value:d},e.list.push(e.entry),this[1].m.next=e.entry,this[1].m=e.entry,this.size++);return this};l.prototype.delete=function(a){a=h(this,a);return a.entry&&a.list?(a.list.splice(a.index,1),a.list.length||delete this[0][a.id],a.entry.m.next=a.entry.next,
a.entry.next.m=a.entry.m,a.entry.head=null,this.size--,!0):!1};l.prototype.clear=function(){this[0]={};this[1]=this[1].m=c();this.size=0};l.prototype.has=function(a){return!!h(this,a).entry};l.prototype.get=function(a){return(a=h(this,a).entry)&&a.value};l.prototype.entries=function(){return g(this,function(a){return[a.key,a.value]})};l.prototype.keys=function(){return g(this,function(a){return a.key})};l.prototype.values=function(){return g(this,function(a){return a.value})};l.prototype.forEach=
function(a,d){for(var e=this.entries(),k;!(k=e.next()).done;)k=k.value,a.call(d,k[1],k[0],this)};l.prototype[Symbol.iterator]=l.prototype.entries;var f=0;return l});
x("Set",function(b){function c(g){this.g=new Map;if(g){g=t(g);for(var h;!(h=g.next()).done;)this.add(h.value)}this.size=this.g.size}if(function(){if(!b||typeof b!="function"||!b.prototype.entries||typeof Object.seal!="function")return!1;try{var g=Object.seal({x:4}),h=new b(t([g]));if(!h.has(g)||h.size!=1||h.add(g)!=h||h.size!=1||h.add({x:4})!=h||h.size!=2)return!1;var l=h.entries(),m=l.next();if(m.done||m.value[0]!=g||m.value[1]!=g)return!1;m=l.next();return m.done||m.value[0]==g||m.value[0].x!=4||
m.value[1]!=m.value[0]?!1:l.next().done}catch(f){return!1}}())return b;c.prototype.add=function(g){g=g===0?0:g;this.g.set(g,g);this.size=this.g.size;return this};c.prototype.delete=function(g){g=this.g.delete(g);this.size=this.g.size;return g};c.prototype.clear=function(){this.g.clear();this.size=0};c.prototype.has=function(g){return this.g.has(g)};c.prototype.entries=function(){return this.g.entries()};c.prototype.values=function(){return this.g.values()};c.prototype.keys=c.prototype.values;c.prototype[Symbol.iterator]=
c.prototype.values;c.prototype.forEach=function(g,h){var l=this;this.g.forEach(function(m){return g.call(h,m,m,l)})};return c});(function(){function b(){return m?Promise.resolve(m):f?f:f=fetch("https://www.gstatic.com/bard-maui/resources/material-design-icon-names.804824289.json").then(function(a){if(!a.ok)throw Error("HTTP error! status: "+a.status+" fetching https://www.gstatic.com/bard-maui/resources/material-design-icon-names.804824289.json");return a.json()}).then(function(a){if(!Array.isArray(a))throw new TypeError("Fetched icon names from https://www.gstatic.com/bard-maui/resources/material-design-icon-names.804824289.json is not an array.");
return m=a}).catch(function(a){console.error("IconChecker: Failed to load valid icon names from https://www.gstatic.com/bard-maui/resources/material-design-icon-names.804824289.json.",a);f=null;throw a;})}function c(a){var d,e,k,p;return I(new H(new B(function(n){switch(n.h){case 1:d=(a.textContent||"").trim();if(!d||a.classList.contains("js-replaced-missing-icon")&&d==="radio_button_unchecked")return n.return();e=window.getComputedStyle(a);if(e.display==="none"||e.visibility==="hidden")return n.return();
n.l=2;var r=b();n.h=4;return{value:r};case 4:k=n.u;n.h=3;n.l=0;break;case 2:return n.l=0,n.i=null,console.warn('IconChecker: Skipping check for icon "'+d+'" as valid names could not be loaded.'),n.return();case 3:(p=k.includes(d))?a.classList.contains("js-replaced-missing-icon")&&a.classList.remove("js-replaced-missing-icon"):d==="radio_button_unchecked"&&a.classList.contains("js-replaced-missing-icon")||(a.textContent="radio_button_unchecked",a.classList.add("js-replaced-missing-icon")),n.h=0}})))}
function g(a){a=a===void 0?document.body:a;a.querySelectorAll(l).forEach(function(d){c(d)})}function h(){b().catch(function(){});document.fonts.ready.then(function(){requestAnimationFrame(function(){g(document.body);(new MutationObserver(function(a){var d=new Set;a=t(a);for(var e=a.next();!e.done;e=a.next())if(e=e.value,e.type==="childList")e.addedNodes.forEach(function(p){p.nodeType===Node.ELEMENT_NODE&&(p.matches(l)&&d.add(p),p.querySelectorAll(l).forEach(function(n){d.add(n)}))});else if(e.type===
"attributes"&&e.attributeName==="class"){var k=e.target;e.target.nodeType===Node.ELEMENT_NODE&&k.matches(l)&&d.add(k)}else e.type==="characterData"&&e.target.parentNode&&(e=e.target.parentNode,e.nodeType===Node.ELEMENT_NODE&&e.matches(l)&&d.add(e));d.size>0&&setTimeout(function(){d.forEach(function(p){c(p)})},500)})).observe(document.body,{childList:!0,subtree:!0,attributes:!0,attributeFilter:["class"],characterData:!0})})}).catch(function(a){console.error("IconChecker: Font loading error. Scanning icons anyway.",
a);requestAnimationFrame(function(){g(document.body)})})}var l=["material-icons","material-symbols-outlined","material-symbols-rounded","material-symbols-sharp"].map(function(a){return"."+a}).join(","),m=null,f=null;document.readyState==="loading"?document.addEventListener("DOMContentLoaded",function(){h()}):h()})();}).call(this);

</script>

    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SysAdmin: Certificación de Backups</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;600&amp;family=Inter:wght@400;700&amp;display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@24,400,1,0" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0f172a; /* Slate 900 */
            color: #e2e8f0;
        }
        .term-font {
            font-family: 'Fira Code', monospace;
        }
        .scanline {
            background: linear-gradient(to bottom, rgba(255,255,255,0), rgba(255,255,255,0) 50%, rgba(0,0,0,0.1) 50%, rgba(0,0,0,0.1));
            background-size: 100% 4px;
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #1e293b; }
        ::-webkit-scrollbar-thumb { background: #3b82f6; border-radius: 4px; }
    </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.absolute{position:absolute}.relative{position:relative}.inset-0{inset:0px}.z-40{z-index:40}.z-50{z-index:50}.mx-auto{margin-left:auto;margin-right:auto}.mb-1{margin-bottom:0.25rem}.mb-2{margin-bottom:0.5rem}.mb-4{margin-bottom:1rem}.mb-6{margin-bottom:1.5rem}.mb-8{margin-bottom:2rem}.ml-4{margin-left:1rem}.mt-4{margin-top:1rem}.mt-6{margin-top:1.5rem}.mt-8{margin-top:2rem}.mr-4{margin-right:1rem}.inline-block{display:inline-block}.flex{display:flex}.grid{display:grid}.hidden{display:none}.h-2{height:0.5rem}.h-3{height:0.75rem}.h-full{height:100%}.h-screen{height:100vh}.h-8{height:2rem}.min-h-\[300px\]{min-height:300px}.w-0{width:0px}.w-3{width:0.75rem}.w-full{width:100%}.w-8{width:2rem}.max-w-4xl{max-width:56rem}.max-w-lg{max-width:32rem}.flex-1{flex:1 1 0%}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.flex-col{flex-direction:column}.items-start{align-items:flex-start}.items-end{align-items:flex-end}.items-center{align-items:center}.justify-end{justify-content:flex-end}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-2{gap:0.5rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.overflow-hidden{overflow:hidden}.overflow-y-auto{overflow-y:auto}.rounded{border-radius:0.25rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-l{border-top-left-radius:0.25rem;border-bottom-left-radius:0.25rem}.border{border-width:1px}.border-b{border-bottom-width:1px}.border-l-4{border-left-width:4px}.border-blue-400{--tw-border-opacity:1;border-color:rgb(96 165 250 / var(--tw-border-opacity, 1))}.border-blue-500{--tw-border-opacity:1;border-color:rgb(59 130 246 / var(--tw-border-opacity, 1))}.border-slate-500{--tw-border-opacity:1;border-color:rgb(100 116 139 / var(--tw-border-opacity, 1))}.border-slate-600{--tw-border-opacity:1;border-color:rgb(71 85 105 / var(--tw-border-opacity, 1))}.border-slate-700{--tw-border-opacity:1;border-color:rgb(51 65 85 / var(--tw-border-opacity, 1))}.border-green-500{--tw-border-opacity:1;border-color:rgb(34 197 94 / var(--tw-border-opacity, 1))}.border-red-400{--tw-border-opacity:1;border-color:rgb(248 113 113 / var(--tw-border-opacity, 1))}.border-red-500{--tw-border-opacity:1;border-color:rgb(239 68 68 / var(--tw-border-opacity, 1))}.border-green-400{--tw-border-opacity:1;border-color:rgb(74 222 128 / var(--tw-border-opacity, 1))}.bg-blue-500{--tw-bg-opacity:1;background-color:rgb(59 130 246 / var(--tw-bg-opacity, 1))}.bg-blue-600{--tw-bg-opacity:1;background-color:rgb(37 99 235 / var(--tw-bg-opacity, 1))}.bg-blue-700{--tw-bg-opacity:1;background-color:rgb(29 78 216 / var(--tw-bg-opacity, 1))}.bg-green-500{--tw-bg-opacity:1;background-color:rgb(34 197 94 / var(--tw-bg-opacity, 1))}.bg-red-500{--tw-bg-opacity:1;background-color:rgb(239 68 68 / var(--tw-bg-opacity, 1))}.bg-slate-700{--tw-bg-opacity:1;background-color:rgb(51 65 85 / var(--tw-bg-opacity, 1))}.bg-slate-700\/50{background-color:rgb(51 65 85 / 0.5)}.bg-slate-800{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.bg-slate-800\/50{background-color:rgb(30 41 59 / 0.5)}.bg-slate-900{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.bg-yellow-500{--tw-bg-opacity:1;background-color:rgb(234 179 8 / var(--tw-bg-opacity, 1))}.bg-green-900\/20{background-color:rgb(20 83 45 / 0.2)}.bg-red-600{--tw-bg-opacity:1;background-color:rgb(220 38 38 / var(--tw-bg-opacity, 1))}.bg-red-900\/20{background-color:rgb(127 29 29 / 0.2)}.bg-red-900\/50{background-color:rgb(127 29 29 / 0.5)}.bg-green-600{--tw-bg-opacity:1;background-color:rgb(22 163 74 / var(--tw-bg-opacity, 1))}.bg-green-900\/50{background-color:rgb(20 83 45 / 0.5)}.p-4{padding:1rem}.p-6{padding:1.5rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-4{padding-left:1rem;padding-right:1rem}.px-6{padding-left:1.5rem;padding-right:1.5rem}.px-8{padding-left:2rem;padding-right:2rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-10{padding-top:2.5rem;padding-bottom:2.5rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.text-left{text-align:left}.text-center{text-align:center}.text-right{text-align:right}.text-2xl{font-size:1.5rem;line-height:2rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-5xl{font-size:3rem;line-height:1}.text-6xl{font-size:3.75rem;line-height:1}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-bold{font-weight:700}.leading-relaxed{line-height:1.625}.tracking-wider{letter-spacing:0.05em}.text-blue-300{--tw-text-opacity:1;color:rgb(147 197 253 / var(--tw-text-opacity, 1))}.text-blue-400{--tw-text-opacity:1;color:rgb(96 165 250 / var(--tw-text-opacity, 1))}.text-green-400{--tw-text-opacity:1;color:rgb(74 222 128 / var(--tw-text-opacity, 1))}.text-slate-300{--tw-text-opacity:1;color:rgb(203 213 225 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-slate-200{--tw-text-opacity:1;color:rgb(226 232 240 / var(--tw-text-opacity, 1))}.text-red-100{--tw-text-opacity:1;color:rgb(254 226 226 / var(--tw-text-opacity, 1))}.text-red-400{--tw-text-opacity:1;color:rgb(248 113 113 / var(--tw-text-opacity, 1))}.text-red-500{--tw-text-opacity:1;color:rgb(239 68 68 / var(--tw-text-opacity, 1))}.text-green-100{--tw-text-opacity:1;color:rgb(220 252 231 / var(--tw-text-opacity, 1))}.text-green-500{--tw-text-opacity:1;color:rgb(34 197 94 / var(--tw-text-opacity, 1))}.opacity-20{opacity:0.2}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.backdrop-blur-sm{--tw-backdrop-blur:blur(4px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-colors{transition-property:color, background-color, border-color, fill, stroke, -webkit-text-decoration-color;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, -webkit-text-decoration-color;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-500{transition-duration:500ms}.hover\:border-blue-400:hover{--tw-border-opacity:1;border-color:rgb(96 165 250 / var(--tw-border-opacity, 1))}.hover\:bg-blue-500:hover{--tw-bg-opacity:1;background-color:rgb(59 130 246 / var(--tw-bg-opacity, 1))}.hover\:bg-blue-600:hover{--tw-bg-opacity:1;background-color:rgb(37 99 235 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-600:hover{--tw-bg-opacity:1;background-color:rgb(71 85 105 / var(--tw-bg-opacity, 1))}.group:hover .group-hover\:bg-blue-600{--tw-bg-opacity:1;background-color:rgb(37 99 235 / var(--tw-bg-opacity, 1))}.group:hover .group-hover\:text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}@media (min-width: 768px){.md\:p-8{padding:2rem}.md\:text-2xl{font-size:1.5rem;line-height:2rem}.md\:text-base{font-size:1rem;line-height:1.5rem}}</style></head>
<body class="h-screen flex flex-col relative overflow-hidden">

    <!-- Scanline Overlay -->
    <div class="absolute inset-0 scanline pointer-events-none z-50 opacity-20"></div>

    <!-- Header Terminal Style -->
    <header class="bg-slate-900 border-b border-slate-700 p-4 flex justify-between items-center z-40 shadow-lg">
        <div class="flex items-center gap-3">
            <div class="w-3 h-3 rounded-full bg-red-500"></div>
            <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
            <div class="w-3 h-3 rounded-full bg-green-500"></div>
            <span class="ml-4 term-font text-green-400 font-bold text-sm md:text-base">root@backup-server:~# ./start_exam.sh</span>
        </div>
        <button onclick="downloadExam()" class="flex items-center gap-2 bg-blue-700 hover:bg-blue-600 text-white px-4 py-1.5 rounded text-sm font-bold transition shadow-lg border border-blue-500">
            <span class="material-symbols-outlined text-lg">download</span>
            <span>DESCARGAR EXAMEN.HTML</span>
        </button>
    </header>

    <!-- Main Content -->
    <main class="flex-1 overflow-y-auto p-4 md:p-8 flex justify-center items-start">
        <div class="w-full max-w-4xl">
            
            <!-- Progress Bar -->
            <div class="mb-6 flex justify-between items-end">
                <div>
                    <h1 class="text-2xl font-bold text-white mb-1">Módulo: Estrategias de Respaldo</h1>
                    <p class="text-slate-400 text-sm">Evaluación técnica para Administradores de Sistemas</p>
                </div>
                <div class="text-right">
                    <span class="term-font text-xl font-bold text-blue-400" id="progress-text">FIN</span>
                </div>
            </div>
            <div class="w-full bg-slate-800 h-2 rounded-full mb-8 overflow-hidden border border-slate-700">
                <div id="progress-bar" class="bg-blue-500 h-full w-0 transition-all duration-500" style="width: 100%;"></div>
            </div>

            <!-- Quiz Container -->
            <div id="quiz-container" class="bg-slate-800/50 border border-slate-700 rounded-lg p-6 md:p-8 shadow-2xl relative backdrop-blur-sm">
                
                <!-- Question Area -->
                <div id="question-area" class="min-h-[300px] hidden">
                    <span class="inline-block px-3 py-1 rounded bg-slate-700 text-blue-300 text-xs font-bold mb-4 term-font tracking-wider" id="q-category">CLOUD</span>
                    
                    <h2 class="text-xl md:text-2xl font-bold text-white mb-6 leading-relaxed" id="q-text">¿Qué es el modelo de 'Responsabilidad Compartida' cuando realizamos backups de servicios SaaS como Microsoft 365 o Google Workspace?</h2>

                    <!-- Options Grid -->
                    <div class="grid grid-cols-1 gap-4" id="options-grid"><button class="w-full text-left p-4 rounded bg-slate-700 hover:bg-slate-600 border border-slate-600 hover:border-blue-400 transition-all text-slate-200 group flex items-center" disabled="">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-800 border border-slate-500 mr-4 text-sm font-bold group-hover:bg-blue-600 group-hover:text-white transition-colors">A</span>
                        <span>El proveedor (Microsoft/Google) es responsable de todo, incluidos los backups de mis datos.</span>
                    </button><button class="w-full text-left p-4 rounded bg-slate-700 hover:bg-slate-600 border border-slate-600 hover:border-blue-400 transition-all text-slate-200 group flex items-center bg-green-900/20 border-green-500" disabled="">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-800 border border-slate-500 mr-4 text-sm font-bold group-hover:bg-blue-600 group-hover:text-white transition-colors">B</span>
                        <span>El proveedor garantiza la infraestructura y el uptime, pero los datos y su recuperación son responsabilidad del cliente.</span>
                    </button><button class="w-full text-left p-4 rounded hover:bg-slate-600 border hover:border-blue-400 transition-all text-slate-200 group flex items-center bg-red-900/50 border-red-500 text-red-100" disabled="">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-800 border border-slate-500 mr-4 text-sm font-bold group-hover:bg-blue-600 group-hover:text-white transition-colors bg-red-600 border-red-400">C</span>
                        <span>El cliente solo es responsable si usa servidores físicos.</span>
                    </button><button class="w-full text-left p-4 rounded bg-slate-700 hover:bg-slate-600 border border-slate-600 hover:border-blue-400 transition-all text-slate-200 group flex items-center" disabled="">
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-800 border border-slate-500 mr-4 text-sm font-bold group-hover:bg-blue-600 group-hover:text-white transition-colors">D</span>
                        <span>El proveedor hace backups de mis correos por 10 años por defecto.</span>
                    </button></div>

                    <!-- Feedback Panel (Hidden initially) -->
                    <div id="feedback-panel" class="mt-6 p-4 rounded-l border-l-4 transition-all animate-fade-in bg-red-900/20 border-red-500">
                        <div class="flex items-start gap-3">
                            <span class="material-symbols-outlined text-3xl text-red-500" id="fb-icon">cancel</span>
                            <div>
                                <h3 class="font-bold text-lg mb-1 text-red-400" id="fb-title">Incorrecto</h3>
                                <p class="text-slate-300 text-sm leading-relaxed" id="fb-desc">Es un error común pensar que la nube lo guarda todo. Microsoft/Google garantizan que el *servicio* no se caiga (disponibilidad), pero si tú borras un correo por error o un empleado malintencionado elimina archivos, es responsabilidad del cliente tener una copia de seguridad externa.</p>
                            </div>
                        </div>
                        <div class="mt-4 flex justify-end">
                            <button onclick="quiz.next()" class="bg-slate-700 hover:bg-slate-600 text-white px-6 py-2 rounded font-bold transition flex items-center gap-2 border border-slate-500">
                                SIGUIENTE <span class="material-symbols-outlined">arrow_forward</span>
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Final Score (Hidden initially) -->
                <div id="score-area" class="text-center py-10">
                    <div class="inline-block p-6 rounded-full bg-slate-700/50 mb-6 border border-slate-600">
                        <span class="material-symbols-outlined text-6xl text-blue-400">dns</span>
                    </div>
                    <h2 class="text-3xl font-bold text-white mb-2">Examen Finalizado</h2>
                    <div class="text-5xl font-bold term-font text-blue-400 mb-6" id="final-score">17%</div>
                    <p class="text-slate-300 mb-8 max-w-lg mx-auto" id="final-msg">Necesitas estudiar más. Los backups son la última línea de defensa y no se permiten errores.</p>
                    
                    <button onclick="location.reload()" class="bg-blue-600 hover:bg-blue-500 text-white px-8 py-3 rounded font-bold transition shadow-lg border border-blue-400">
                        REINICIAR SISTEMA
                    </button>
                </div>

            </div>

            <!-- Footer Info -->
            <div class="mt-8 text-center text-slate-500 text-xs term-font">
                SYS_ADMIN_TRAINING_MODULE_V1.0 || SECURE_CONNECTION
            </div>
        </div>
    </main>

    <script>
        // --- BASE DE DATOS DE PREGUNTAS ---
        const questions = [
            {
                category: "FUNDAMENTOS",
                text: "En la gestión de backups, ¿en qué consiste la regla de oro '3-2-1'?",
                options: [
                    "3 copias de datos, 2 en la nube, 1 en cinta.",
                    "3 copias de datos, en 2 medios diferentes, 1 de ellas fuera del sitio (off-site).",
                    "3 administradores, 2 servidores de backup, 1 auditoría anual.",
                    "Realizar backups a las 3 AM, 2 veces por semana, con 1 verificación."
                ],
                correct: 1,
                explanation: "La regla 3-2-1 es el estándar de la industria: Tener 3 copias totales (1 producción + 2 backups), usar 2 tipos de soportes distintos (ej. Disco y Nube/Cinta) para evitar fallos de hardware simultáneos, y mantener 1 copia fuera de las instalaciones para protegerse de desastres físicos (incendios, robos)."
            },
            {
                category: "TIPOS DE BACKUP",
                text: "Necesitas restaurar un servidor lo más rápido posible (menor RTO). ¿Qué estrategia de backup facilita una restauración más veloz, aunque el backup tome más espacio?",
                options: [
                    "Backup Incremental Diario.",
                    "Backup Diferencial Diario.",
                    "Backup Completo (Full) Diario.",
                    "Backup Sintético."
                ],
                correct: 2,
                explanation: "Un Backup Completo contiene todos los datos necesarios en un solo archivo/set. Para restaurar, solo necesitas el último Full. Los incrementales o diferenciales requieren procesar primero el último Full y luego añadir secuencialmente los cambios, lo cual es más lento (mayor RTO)."
            },
            {
                category: "SEGURIDAD",
                text: "Para protegerse contra ataques de Ransomware moderno que intentan cifrar incluso las copias de seguridad, ¿qué característica es esencial en el almacenamiento del backup?",
                options: [
                    "Deduplicación.",
                    "Inmutabilidad.",
                    "Compresión.",
                    "Replicación síncrona."
                ],
                correct: 1,
                explanation: "La Inmutabilidad (WORM - Write Once Read Many) impide que los datos sean modificados o eliminados durante un periodo de tiempo definido, incluso por el administrador root. Si entra un ransomware, no podrá cifrar ni borrar esos backups inmutables."
            },
            {
                category: "MÉTRICAS",
                text: "La gerencia te indica que, en caso de desastre, la empresa no puede permitirse perder más de 1 hora de datos transaccionales. ¿A qué métrica se refiere esto?",
                options: [
                    "RTO (Recovery Time Objective).",
                    "RPO (Recovery Point Objective).",
                    "MTBF (Mean Time Between Failures).",
                    "ROI (Return on Investment)."
                ],
                correct: 1,
                explanation: "El RPO (Objetivo de Punto de Recuperación) define la cantidad máxima de datos (medida en tiempo) que es aceptable perder. Si el RPO es 1 hora, debes hacer backups al menos cada hora. El RTO se refiere a cuánto tiempo tardas en volver a estar online."
            },
            {
                category: "OPERACIONES",
                text: "Realizas un Backup Completo el Domingo. El Lunes, Martes y Miércoles haces backups Incrementales. El Jueves el servidor falla. ¿Qué necesitas para restaurar?",
                options: [
                    "Solo el backup Incremental del Miércoles.",
                    "El Full del Domingo y el Incremental del Miércoles.",
                    "El Full del Domingo y todos los Incrementales (Lunes, Martes, Miércoles).",
                    "El Full del Domingo y el Diferencial del Miércoles."
                ],
                correct: 2,
                explanation: "El backup Incremental solo guarda lo que cambió desde el *último* backup (sea full o incremental). Por tanto, es una cadena. Necesitas el Full base y *todos* los eslabones de la cadena incremental hasta el punto de falla."
            },
            {
                category: "CLOUD",
                text: "¿Qué es el modelo de 'Responsabilidad Compartida' cuando realizamos backups de servicios SaaS como Microsoft 365 o Google Workspace?",
                options: [
                    "El proveedor (Microsoft/Google) es responsable de todo, incluidos los backups de mis datos.",
                    "El proveedor garantiza la infraestructura y el uptime, pero los datos y su recuperación son responsabilidad del cliente.",
                    "El cliente solo es responsable si usa servidores físicos.",
                    "El proveedor hace backups de mis correos por 10 años por defecto."
                ],
                correct: 1,
                explanation: "Es un error común pensar que la nube lo guarda todo. Microsoft/Google garantizan que el *servicio* no se caiga (disponibilidad), pero si tú borras un correo por error o un empleado malintencionado elimina archivos, es responsabilidad del cliente tener una copia de seguridad externa."
            }
        ];

        // --- LÓGICA DEL EXAMEN ---
        const quiz = {
            index: 0,
            score: 0,
            active: true,

            init: function() {
                this.index = 0;
                this.score = 0;
                this.active = true;
                this.updateProgress();
                this.renderQuestion();
                document.getElementById('score-area').classList.add('hidden');
                document.getElementById('question-area').classList.remove('hidden');
            },

            renderQuestion: function() {
                const q = questions[this.index];
                document.getElementById('q-category').innerText = q.category;
                document.getElementById('q-text').innerText = q.text;
                
                const grid = document.getElementById('options-grid');
                grid.innerHTML = ''; // Limpiar
                document.getElementById('feedback-panel').classList.add('hidden');

                q.options.forEach((opt, i) => {
                    const btn = document.createElement('button');
                    btn.className = "w-full text-left p-4 rounded bg-slate-700 hover:bg-slate-600 border border-slate-600 hover:border-blue-400 transition-all text-slate-200 group flex items-center";
                    btn.onclick = () => this.checkAnswer(i, btn);
                    
                    btn.innerHTML = `
                        <span class="w-8 h-8 flex items-center justify-center rounded-full bg-slate-800 border border-slate-500 mr-4 text-sm font-bold group-hover:bg-blue-600 group-hover:text-white transition-colors">${String.fromCharCode(65+i)}</span>
                        <span>${opt}</span>
                    `;
                    grid.appendChild(btn);
                });
            },

            checkAnswer: function(selectedIndex, btnElement) {
                if (!this.active) return;
                this.active = false;

                const q = questions[this.index];
                const grid = document.getElementById('options-grid');
                const feedback = document.getElementById('feedback-panel');
                
                // Deshabilitar todos los botones
                Array.from(grid.children).forEach(b => b.disabled = true);

                const isCorrect = selectedIndex === q.correct;
                
                if (isCorrect) {
                    this.score++;
                    btnElement.classList.remove('bg-slate-700', 'border-slate-600');
                    btnElement.classList.add('bg-green-900/50', 'border-green-500', 'text-green-100');
                    btnElement.querySelector('span').classList.add('bg-green-600', 'border-green-400');
                    
                    // Feedback UI
                    feedback.className = "mt-6 p-4 rounded-l border-l-4 transition-all animate-fade-in bg-green-900/20 border-green-500";
                    document.getElementById('fb-icon').innerText = "check_circle";
                    document.getElementById('fb-icon').className = "material-symbols-outlined text-3xl text-green-500";
                    document.getElementById('fb-title').innerText = "¡Correcto!";
                    document.getElementById('fb-title').className = "font-bold text-lg mb-1 text-green-400";
                } else {
                    btnElement.classList.remove('bg-slate-700', 'border-slate-600');
                    btnElement.classList.add('bg-red-900/50', 'border-red-500', 'text-red-100');
                    btnElement.querySelector('span').classList.add('bg-red-600', 'border-red-400');

                    // Highlight correct one
                    const correctBtn = grid.children[q.correct];
                    correctBtn.classList.add('bg-green-900/20', 'border-green-500');

                    // Feedback UI
                    feedback.className = "mt-6 p-4 rounded-l border-l-4 transition-all animate-fade-in bg-red-900/20 border-red-500";
                    document.getElementById('fb-icon').innerText = "cancel";
                    document.getElementById('fb-icon').className = "material-symbols-outlined text-3xl text-red-500";
                    document.getElementById('fb-title').innerText = "Incorrecto";
                    document.getElementById('fb-title').className = "font-bold text-lg mb-1 text-red-400";
                }

                document.getElementById('fb-desc').innerText = q.explanation;
                feedback.classList.remove('hidden');
            },

            next: function() {
                this.index++;
                this.active = true;
                this.updateProgress();

                if (this.index < questions.length) {
                    this.renderQuestion();
                } else {
                    this.showResults();
                }
            },

            updateProgress: function() {
                const total = questions.length;
                document.getElementById('progress-text').innerText = `${this.index}/${total}`;
                const pct = (this.index / total) * 100;
                document.getElementById('progress-bar').style.width = `${pct}%`;
            },

            showResults: function() {
                document.getElementById('question-area').classList.add('hidden');
                document.getElementById('score-area').classList.remove('hidden');
                
                const pct = Math.round((this.score / questions.length) * 100);
                document.getElementById('final-score').innerText = `${pct}%`;
                
                let msg = "";
                if (pct === 100) msg = "¡Excelente! Nivel SysAdmin Senior. Dominas las estrategias de backup a la perfección.";
                else if (pct >= 80) msg = "Muy bien. Tienes conocimientos sólidos, listo para operar en entornos reales.";
                else if (pct >= 60) msg = "Aprobado. Conoces los fundamentos, pero repasa los conceptos de RTO/RPO y tipos de backup.";
                else msg = "Necesitas estudiar más. Los backups son la última línea de defensa y no se permiten errores.";
                
                document.getElementById('final-msg').innerText = msg;
                document.getElementById('progress-bar').style.width = '100%';
                document.getElementById('progress-text').innerText = 'FIN';
            }
        };

        // Iniciar
        quiz.init();

        // --- FUNCIÓN DE DESCARGA PORTÁTIL ---
        function downloadExam() {
            // Obtenemos el HTML actual
            const htmlContent = document.documentElement.outerHTML;
            
            // Creamos un Blob
            const blob = new Blob([`<!DOCTYPE html>${htmlContent}`], { type: 'text/html' });
            
            // Creamos link de descarga
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'examen_backups_offline.html';
            document.body.appendChild(a);
            a.click();
            
            // Limpieza
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            
            alert('¡Examen descargado! \n\nInstrucciones para tus alumnos:\n1. Envía el archivo "examen_backups_offline.html".\n2. Solo necesitan hacer doble clic para abrirlo en Chrome, Edge o Firefox.\n3. No requiere internet (excepto para cargar los iconos visuales, pero funciona igual sin ellos).');
        }
    </script>


</body></html>
