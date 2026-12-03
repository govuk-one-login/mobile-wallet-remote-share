# Spec review — open questions

Compiled from `docs/spec-review/1.1-business-summary.md`, `1.2-dc-api.md` and `1.3-dc-api-annex-c.md`. Doc 1.0 and Doc 1.4 are not covered. Each question keeps the location it came from, written as `Doc <number> <step or section>`. Where a question appears in more than one document, every location is listed. The questions are as the previous agent raised them. None has been answered or checked against the specifications.

Part A holds the items the agent marked "Open point for reviewer". Part B holds the gaps the agent marked "Not specified in supplied specs", which were not raised as questions but need an answer before or during the build. Spec clauses are given as the agent cited them.

## Part A — Open points for reviewer

| # | Question | Options given | Clauses | Source |
|---|---|---|---|---|
| A1 | Do the `COSE_Key` rules of 18013-5 §9.1.5.2 (only `x`, `y`, `crv`; uncompressed form) apply to the Annex C `recipientPublicKey`? | Apply them; treat them as not applying | 18013-5 §9.1.5.2; 18013-7 §C.2, §C.4 | Doc 1.3 step 1; Doc 1.1 §5 (item d) |
| A2 | Do the "device retrieval" conditions in 18013-5 apply to Annex C? | They apply (the structures are the device retrieval ones); they do not apply | 18013-5 §7.2.1, §9.1.2.2, §9.1.3.2, §9.1.4.2; 18013-7 §6.4.3.1, §C.1, §6.4.4.2 | Doc 1.3 step 7 (second open point); Doc 1.1 §5 |
| A3 | How does `deviceMac` work in Annex C, given there is no reader ephemeral key? The transcript has `null` where `EReaderKeyBytes` would be. | (a) handle `deviceSignature` only; (b) the HPKE recipient key also acts as `EReaderKey`; (c) `macKeys` per 18013-7 §A.5, gated on a `DeviceEngagement` capability that Annex C does not carry; (d) something not in the supplied specs | 18013-5 §9.1.3.4, §9.1.3.5; 18013-7 §A.2, §A.5, §6.4.4.2, §C.2, §C.5 | Doc 1.3 step 7 (first open point); Doc 1.1 §5 |
| A4 | Should request data be fetched before the user's click or after it? The activation lasts "a few seconds" and the spec does not say where request data is produced. | Prepare before the click; fetch after the click | w3c §6.2, §10.3, §10.4, §2.3, §6.4 | Doc 1.2 step 3; Doc 1.1 §5 |
| A5 | Which error does a page see when a request is already in progress? `NotAllowedError` in one place and `InvalidStateError` in another. | Treat both as the same condition; distinguish them | w3c §6.2, §6.9 | Doc 1.2 step 4; Doc 1.1 §5 |
| A6 | How binding is the wording on response encryption for protocols? The statements use "required", "mandating" and "mandated", but all sit in non-normative sections. | Read it as an ecosystem expectation that w3c does not itself require; read it as binding on protocols | w3c §1, §5, §10.1.2, §10.2, §10.4, §11.1, §11.3.1.7, §11.5.1; OID4VP §A.2 | Doc 1.2 section X (Response encryption); Doc 1.1 §4 (item 3) and §5 |
| A7 | Which form of the origin string does the OID4VP transcript hash? §B.2.6.2 gives `https://example.com` with no `origin:` prefix, while §A.4 gives `origin:https://...` for the audience. | The §B.2.6.2 form for the mdoc transcript with the §A.4 rule for formats with an `aud` claim; one form for both; something else | OID4VP §2, §A.4, §B.2.6.2 | Doc 1.1 §5 |
| A8 | Must a wallet validate a signed request's signature over the DC API? The `x509_san_dns` text says the wallet MUST validate it, and the prefix introduction says it is at the wallet's discretion. | The MUST applies when the wallet validates; the discretion overrides the MUST; something else | OID4VP §5.9.3, §A.3.2 | Doc 1.1 §5 |
| A9 | Is `vp_formats_supported` always included, and is `aud` included in the request object? | (a) always include `vp_formats_supported`, or only when needed; (b) include `aud`, or omit it | OID4VP §5.1, §11.1, §5.8, §A.2, §A.3.2 | Doc 1.1 §5 (items a, b) |
| A10 | Which `DeviceRequest` version does an Annex C request use when `macKeys` is not present? 18013-5 gives "1.0" and 18013-7 §A.5 gives "1.1" when `macKeys` is present. | Not stated | 18013-5 §8.3.2.1.2.1; 18013-7 §A.1, §A.2, §A.5 | Doc 1.1 §5 (item c); Doc 1.3 step 3 |
| A11 | Doc 1.1's top table uses the column "Section(s) of this document that rely on it" instead of the agreed "Steps in this document that use it". This is a document format question, not a spec question. | Keep this column; use the agreed wording with section numbers | — | Doc 1.1 (before §1) |

## Part B — Gaps marked "Not specified in supplied specs"

### Annex C request and key handling (Doc 1.3)

| # | Gap | Source |
|---|---|---|
| B1 | Whether a recipient key may be reused across transactions, and whether the 18013-5 §E.8.3 advice to destroy ephemeral keys applies to it. | Doc 1.3 step 1 |
| B2 | Transaction lifetime and expiry for Annex C. 18013-5 §9.1.1.4 gives a time-out for device retrieval sessions only. | Doc 1.3 step 1 |
| B3 | How the verifier finds the stored transaction when a response arrives. | Doc 1.3 step 1; Doc 1.2 step 5 |
| B4 | Any "one of" or alternative semantics for documents or elements in a `DeviceRequest`. | Doc 1.3 step 3 |
| B5 | How the origin reaches the wallet, and which origin the wallet receives in a cross-origin frame. | Doc 1.3 step 6; Doc 1.2 step 3; Doc 1.1 §5 |
| B6 | What the verifier does when decryption fails, and whether Annex C has an error object. | Doc 1.3 step 5; Doc 1.1 §3 and §5 |
| B7 | What the verifier must do when requested elements are missing or extra elements are returned. | Doc 1.3 step 8 |
| B8 | What the page receives from the backend, how failures are reported to it, and what is stored. | Doc 1.3 step 9; Doc 1.1 §4 (item 8) |
| B9 | How a verifier's reader key and certificate are provisioned, and how a reader certificate or CA becomes known to a wallet. | Doc 1.3 `readerAuth` section; Doc 1.1 §5 |
| B10 | Whether the wallet refuses or continues when `readerAuth` fails. | Doc 1.3 `readerAuth` section |

### DC API (Doc 1.2)

| # | Gap | Source |
|---|---|---|
| B11 | What a verifier's fallback should be when `userAgentAllowsProtocol` returns false or the API is missing. | Doc 1.2 step 1 |
| B12 | What the default Credential Management behaviour returns when the user agent does not support presentation requests. | Doc 1.2 step 3 |
| B13 | The exact duration of transient activation. w3c §10.3 says only "a few seconds". | Doc 1.2 step 3; Doc 1.1 §5 |
| B14 | The meaning of the `'self'` default allowlist for embedded frames (defined by Permissions Policy, which was not supplied). | Doc 1.2 step 3 |
| B15 | Retry and recovery behaviour after each error the page can see. | Doc 1.2 step 4; Doc 1.1 §5 |
| B16 | The endpoint, transport format and authentication of the call that hands the response to the backend. | Doc 1.2 step 5 |

### Business and ecosystem (Doc 1.1)

| # | Gap | Source |
|---|---|---|
| B17 | Which wallets and browsers support which protocol. | Doc 1.1 §5 |
| B18 | An Annex C equivalent of `verifier_info`, an Annex C error structure, and transaction binding for Annex C. | Doc 1.1 §3 |
| B19 | The content of the high-assurance profile appendix that 18013-7 says may be added in future revisions. | Doc 1.1 §1 |
