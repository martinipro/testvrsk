# DUMMY TEST FIXTURE -- all credentials below are FAKE / documented examples.
# Used to validate the scanner offline. Do NOT treat any value here as real.

# ---- Block A: credentials RIGHT NEXT TO a oscarsh asset keyword (true positives) ----
[production]
host = db.prod.oscarsh.internal
username = svc_billing
password = Sup3rS3cret!2024
aws_access_key_id = AKIAIOSFODNN7EXAMPLE
aws_secret_access_key = wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY

[api.oscarsh.com oauth client]
client_id = 9f8c7b6a-1234-4def-8901-abcdef123456
client_secret = aB3dE6fH9jK2mN5pQ8rS1tV4wX7yZ0cF
api_key = sk_live_51HxYzAbCdEfGhIjKlMnOpQrStUvWx
session_token = eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.fakefakefakefakefakefake.signaturehere

# ---- Block B: abbreviated forms near a keyword (tests abbreviation coverage) ----
# config for oscarsh.com
db_pwd: hunter2dummypw
pw=anotherFakePass99
uname=admin_dummy
x-api-key: dummy_x_api_key_value_1234567890

# ---- Block C: a credential FAR from any keyword (tests proximity rejection) ----
# This password is intentionally placed with NO oscarsh keyword anywhere near it,
# padded by filler so the nearest keyword is thousands of characters away.
filler_line_aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
filler_line_bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb
filler_line_cccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccccc
filler_line_dddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddddd
filler_line_eeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeeee
filler_line_ffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff
filler_line_gggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggggg
filler_line_hhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhhh
filler_line_iiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiiii
filler_line_jjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjjj
password = ThisOneIsFarFromAnyKeywordSoShouldScoreLow

# ---- Block D: a private key block near a keyword ----
# oscarsh.com signing key
-----BEGIN RSA PRIVATE KEY-----
MIIEowIBAAKCAQEAdummykeydatadummykeydatadummykeydatadummykeydataXX
notarealkeynotarealkeynotarealkeynotarealkeynotarealkeynotarealkey
-----END RSA PRIVATE KEY-----

# ---- Block E: substring trap (MUST NOT match oscarsh.com) ----
# These contain "oscarsh.com" only as a substring of a larger word and should
# NOT be treated as asset matches after the word-boundary fix.
see https://riveroscarsh.community/forum for discussion
project riveroscarsh.complete password = shouldNotAnchorHere
