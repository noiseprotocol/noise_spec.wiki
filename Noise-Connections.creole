== Handshake Protocol

{{{
C, S   : Client or Server's long-term public key
C', S' : Client or Server's shell public key
Ca, Sa : Authentication data for Client or Server's public key (certs, tacks, etc.)

Client -> Server : C'
Client <- Server : noise_message(S', S, C', Sa)
Client -> Server : noise_message(C', C, S', Ca, shared_secret = enc_key || auth_key)
}}}