An Example for an after-save hook. 

This get's called when an item is added, useful if you want to update your position-field:

```
<?php
/**
 * Set the last position on newly saved object
 */

$object = & $modx->getOption('object',$scriptProperties,null);

$q = $modx->newQuery('CustomClass');
$q->select(array(
   "max(position)",    
)); 

$lastPosition = $modx->getValue($q->prepare());

$object->set('position', ++$lastPosition);
$object->save();
```