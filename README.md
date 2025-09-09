# Leia-SP
# **Um simples script para o leia sp que quando ativo avança para proxima pagina com um intervalo de 1 minuto.**
No **leia sp** aperte **F12** ou clique com o **direito do mouse** e va em **inspecionar** e depois em **console** e cole o script abaixo

```js
javascript:(function(){var f=function(){var s=document.querySelector('span[data-testid="bonsai-icon-caret-right"]');var b=s?s.closest('button'):null;if(b){b.click();console.log('Página avançada! Hora: '+new Date().toLocaleTimeString())}else{console.log('Botão não encontrado.')}};var g=function(){var es=document.querySelectorAll('*');for(var el of es){var t=(el.textContent||el.innerText).toLowerCase();var m=t.match(/(\d+)\s*(de|of)\s*(\d+)/i);if(m){return{current:parseInt(m[1]),total:parseInt(m[3])}}}return null};var i=setInterval(function(){var p=g();if(p&&p.current>=p.total){console.log('Fim do livro! Parando.');clearInterval(i);return}f()},60000);console.log('Automático iniciado! Avança a cada 1 min. Para parar: clearInterval('+i+') no console.');console.log('Teste: Cole f() no console para avançar agora.');})();
```js




