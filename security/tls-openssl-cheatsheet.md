# OpenSSL & TLS Certificate Troubleshooting Cheat Sheet

## Inspect Remote Server Certificate & Chain
```bash
# Show subject, issuer, SANs and validity dates
echo | openssl s_client -servername app.example.com -connect app.example.com:443 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

# Test TLS 1.3 handshake specifically
echo | openssl s_client -tls1_3 -servername app.example.com -connect app.example.com:443 2>/dev/null | grep -E 'Protocol|Cipher'
```

## Verify Local Certificate Matches Private Key
```bash
openssl x509 -noout -modulus -in fullchain.pem | openssl sha256
openssl rsa  -noout -modulus -in privkey.pem   | openssl sha256
```

## Check Certificate Expiry Threshold (Exit Non-Zero If < 14 Days)
```bash
openssl x509 -checkend $((14 * 86400)) -noout -in fullchain.pem
```
