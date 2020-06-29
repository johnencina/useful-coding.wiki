This code is used in order to integrate IAS viewability pixels.
This kind of code is integrated on the module called: Customized Script, at insertion level.
`<script type="application/javascript">`
    `//Pixel viewability`
    `(function(w){`
        `var d=w.document, h=d.getElementsByTagName('head')[0], b=d.body;`
        `var code='',`
        `pixelBoat=d.createElement('img');`
        `pixelBoat.type='image';`
        `pixelBoat.style.width='1px';`
        `pixelBoat.style.height='1px';`
        `pixelBoat.style.border='0px';`
        `pixelBoat.src='URL-doubleclickpixel';`
        `pixelBoat.appendChild(document.createTextNode(code));`
        `if (typeof w.sas_ajax != 'undefined' && w.sas_ajax) w.sas_appendToContainer([sas_formatId] , pixelBoat);`
        `else b.appendChild(pixelBoat);`
    `})(window.top);`
    `//IAS Skeleton - Skeleton`
    `(function(w){`
        `var d=w.document, h=d.getElementsByTagName('head')[0], b=d.body;`
        `var code='',`
        `skeletonFlux=d.createElement('script');`
        `skeletonFlux.type='application/javascript';`
        `skeletonFlux.src='URL-skeleton.js';`
        `skeletonFlux.src+='?ias_adpath=%23sas_[sas_formatId]';`
        `b.appendChild(skeletonFlux);`
    `})(window.top);`
    `//IAS pixel - No Script `
    `(function(w){`
        `var d=w.document, h=d.getElementsByTagName('head')[0], b=d.body;`
        `var code='<IMG SRC="URL-skeleton.gif" BORDER=0 WIDTH=1 HEIGHT=1 ALT="">',`
        `skeletonBack=d.createElement('noscript');`
        `skeletonBack.type='application/javascript';`
        `skeletonBack.appendChild(document.createTextNode(code));`
        `b.appendChild(skeletonBack);`
    `})(window.top);`
`</script>`