
curl -i -d acr_values=agama_challenge -d use_auth_session=true \
     -d flow_name=org.gluu.agama.pw.main -d client_id=cb1d0def-dc80-4bff-815b-ca6057412470 \
     https://admin-ui-test.gluu.org/jans-auth/restv1/authorize-challenge



curl -i -d auth_session=be6f7081-b6b3-4de7-ba1a-5e852d8dd6c1 -d use_auth_session=true --data-urlencode data='{"username": "admin", "password": "Gluu1234."}' https://admin-ui-test.gluu.org/jans-auth/restv1/authorize-challenge



curl -i -d auth_session=be6f7081-b6b3-4de7-ba1a-5e852d8dd6c1 -d use_auth_session=true https://admin-ui-test.gluu.org/jans-auth/restv1/authorize-challenge