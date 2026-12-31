# Errors

Every failure DSM reports, and every refusal of the deck's own, is a
`synology.SynologyError` (kind `"synology"`). The message
names the API and method, and translates DSM's numeric code; the code itself
is the `code` field (0 when DSM gave none), and an HTTP status other than 2xx
is the `status` field:

```text
synology: SYNO.FileStation.List getinfo: /photo/b.jpg: no such file or directory (code 408)
synology: SYNO.API.Auth login: 2-step verification code required (code 403); use loginOtp
synology: SYNO.DSM.Info getinfo: session timeout (code 106); log in again
```

Codes from 400 up mean different things per API (400 is a wrong password for
`SYNO.API.Auth`, a bad parameter for File Station); the deck knows the codes
of the Auth, File Station and Virtual Machine Manager guides and the ones
every API shares. The undocumented APIs get only the shared ones. Branch on
the field, not on the message:

```jennifer
try {
    $c = synology.login($c, "admin", $password);
} catch (e) {
    if ($e.kind == "synology" and $e.code == 403) {
        $c = synology.loginOtp($c, "admin", $password, askForCode(), "");
    } else {
        throw $e;
    }
}
```

A download over its `maxBytes`, a reply over its size cap, or a listing of
more than `MAX_PAGES` (1000) pages is kind `"limit"` (a plain `Error`). So are a request past its idle timeout and a background
task past `withWaitTimeout` (`"timeout"`), a reply cut short (`"closed"`) and
a cancelled task (`"cancelled"`). A host that cannot be reached (connection refused or reset,
DNS, TLS) is a `net.NetError` (kind `"net"`), passed on unchanged: its
`reason` says why, and `sent` false means DSM never got the request.
