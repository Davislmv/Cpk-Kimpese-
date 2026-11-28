# Ajouter l'onglet « Paramètres » (mode sombre) au site CPK

Quatre petits ajouts dans `index.html`. Rien d'autre à changer.

## 1. Dans `<head>`, juste avant `</head>`

```html
<script>
try{var t=localStorage.getItem('cpk-theme');if(t==='light'||t==='dark')document.documentElement.setAttribute('data-theme',t)}catch(e){}
</script>
```

## 2. Dans `<style>`, juste avant `footer{`

```css
.settings{display:grid;gap:1.25rem;margin-top:1.5rem}
.setting-label{font-weight:600;margin:0 0 .6rem}
.seg{display:flex;gap:.5rem;flex-wrap:wrap}
.seg button{font:inherit;font-weight:600;padding:.75rem 1.25rem;border-radius:.5rem;border:2px solid var(--line);background:var(--surface);color:var(--text);cursor:pointer}
.seg button[aria-pressed="true"]{background:var(--accent);color:var(--on-accent);border-color:var(--accent)}
.seg button:focus-visible{outline:3px solid var(--gold);outline-offset:3px}
```

## 3. Dans `<nav>`, après le lien « Localisation »

```html
<a href="#parametres">Paramètres</a>
```

## 4a. Section, juste avant `</main>`

```html
  <section id="parametres">
    <h2>Paramètres</h2>
    <div class="settings">
      <div>
        <p class="setting-label" id="theme-label">Affichage</p>
        <div class="seg" role="group" aria-labelledby="theme-label">
          <button type="button" data-theme-choice="auto">Automatique</button>
          <button type="button" data-theme-choice="light">Clair</button>
          <button type="button" data-theme-choice="dark">Sombre</button>
        </div>
        <p style="color:var(--muted);font-size:.9375rem;margin-top:.75rem">« Automatique » suit le réglage de votre téléphone. Votre choix est mémorisé sur cet appareil.</p>
      </div>
    </div>
  </section>
```

## 4b. Script, juste avant `</body>`

```html
<script>
(function(){
  var root=document.documentElement, btns=document.querySelectorAll('[data-theme-choice]');
  function current(){var t=root.getAttribute('data-theme');return (t==='light'||t==='dark')?t:'auto'}
  function mark(){var c=current();btns.forEach(function(b){b.setAttribute('aria-pressed',b.dataset.themeChoice===c?'true':'false')})}
  btns.forEach(function(b){
    b.addEventListener('click',function(){
      var v=b.dataset.themeChoice;
      if(v==='auto')root.removeAttribute('data-theme');else root.setAttribute('data-theme',v);
      try{if(v==='auto')localStorage.removeItem('cpk-theme');else localStorage.setItem('cpk-theme',v)}catch(e){}
      mark();
    });
  });
  mark();
})();
</script>
```
