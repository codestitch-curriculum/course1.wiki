```
runner.addTest('my test that is guaranteed to blow up', function(assert) {
  assert.isTrue(false, "message from isTrue failure;");
});
runner.addTest('my test that is guaranteed to pass', function(assert) {
  assert.isTrue(true,);
});
```