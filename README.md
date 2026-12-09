[Age public key](https://raw.githubusercontent.com/lunich/keys/refs/heads/master/age.pub)

# 1Password

## Encrypt

```
age -r $(op read op://Private/age-key/public) -o test.txt.age test.txt
```

## Decrypt

```
age -d -i <(op read op://Private/age-key/secret) test.txt.age > test.txt
```
