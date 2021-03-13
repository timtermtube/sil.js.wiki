# Welcome!
Welcome to the sil.js wiki! This wiki is the guide of sil.js.

# Before To Start, You have to know
<p>If you want to know what methods are available in the new thread, </p><a href="https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API"><p>Read There.</p></a>

You CAN'T use some browser native methods with babel natively. if you use, like "self.{NATIVE METHODS}".

You CAN'T use require, import in the new thread. 
and It also means YOU CAN'T USE Node.js modules through the webpack. if you want to load script, use importScripts(url).