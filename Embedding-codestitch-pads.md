put in `head` tag:

```
<link rel="stylesheet" media="screen" href="https://cdnjs.cloudflare.com/ajax/libs/remodal/1.1.0/remodal.min.css" />
<link rel="stylesheet" media="screen" href="https://cdnjs.cloudflare.com/ajax/libs/remodal/1.1.0/remodal-default-theme.min.css" />
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.2.3/jquery.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/remodal/1.1.0/remodal.min.js"></script>
```

then for each pad assignment add something like:

```
<a data-remodal-target="modal1">Count pad</a>
<div class="remodal" style="max-width: 1200px; height:730px;" data-remodal-id="modal1">
  <button data-remodal-action="close" class="remodal-close"></button>
  <p>
    <iframe sandbox="allow-same-origin allow-scripts allow-popups allow-forms" src="//codestitch-web-staging.herokuapp.com/embed/okj__lkjlj" width="100%" height="650px">
    </iframe>
  </p>
</div>
```

* `data-remodal-target` is on `a` tag and needs to match `data-remodal-id`
* `data-remodal-id` on your modal `div` which has `class=remodal`

