You are free to use these APIs, but you need to set the correct `User-Agent` and let me know you are using it. Thanks!

***

# F API

Request:
```
curl -X "POST" "https://api.imink.jone.wang/f" \
     -H 'User-Agent: {{ Your app name }}/{{ Your app version }}' \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d $'{
  "timestamp": "{{ timestamp }}",
  "request_id": "{{ request_id }}",
  "hash_method": "{{ 1 or 2 }}",
  "token": "{{ token }}"
}'
```

Response:
```
{
  "f": "7f1719d946a31d3e7d0c11ac5be08a9c42bd30ed0877761bba6391a71f40d806a32d1f74a847559bf07f"
}
```

# Battle Schedule API

Request:
```
curl "https://api.imink.jone.wang/schedules" \
     -H 'User-Agent: {{Your app name}}/{{Your app version}}'
```

# Salmon Run Schedule API

Request:
```
curl "https://api.imink.jone.wang/salmonrun_schedules" \
     -H 'User-Agent: {{Your app name}}/{{Your app version}}'
```
