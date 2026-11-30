# 2026-11-30
## UPDATED
### Transactions
- Incremented Transactions YAML file version to 1.8.
- Added new ENUMS to fields: status, type, payment_method.apm.provider, payment_method.apm.payment_code_initiator.
- Added new fields: transaction_link_reference.

# 2026-11-26
## UPDATED
### Verifications
- Incremented Verifications YAML file version to 1.2.
- Added new request fields: account_id, merchant_identifier, mode, language, capture_mode, amount, user_reference, authorization_mode, merchant_category_code, account_name_inquiry_mode.
- Added new request objects: payer, device, initiator, additional_merchant_details, account_name_inquiry.
- Added new payment_method fields: storage_mode, account_id, encryption.type.
- Added new payment_method.card fields: funding, pin_block, decryption_required, payment_account_reference_mode, issuer, currency, country, eci, network_token_expiry_month, network_token_expiry_year, track_number, masked_network_token_last4, transaction_link_reference, requestor_reference, payment_account_reference.
- Added new payment_method.bank_transfer fields: verification_level, bank.international_code.
- Added new payment_method.digital_wallet fields: avs_action, tag_response, funding, avs_postal_code_result, payment_account_reference, avs_address_result, cvv_result.
- Added new response examples: Perform a Balance Inquiry - Prepaid Card, Perform ACH verification to validate bank account details.
- Updated descriptions/formatting for entry_mode, fingerprint_mode, encryption.method, encryption.version, encryption.info, authentication.three_ds.eci, and cvv_indicator.
- Updated cvv minLength and card.number example quoting.

# 2026-09-09
## UPDATED
### Links
- Overrode stable Links spec with latest reviewed content from Links-2021-03-22.v1-update.yaml.
- Reason: stable file had not been updated since 2025-08-22 and update file contained the consolidated latest changes.

### Transactions
- Incremented Transactions YAML file version to 1.7.
- Updated dpa_reference field to be required.

# 2026-08-07
## UPDATED
### Transactions
- Added KONEK - Partial Shipment request example.
- Added response header definitions across updated transaction responses.
- Updated id path parameter descriptions for refund and reversal endpoints.
- Changed id path parameter schemas to inline type string for updated endpoints.
- Fixed typo in total_record_count description (resoures -> resources).

# 2026-07-23
## UPDATED
### Access Token
- updated list of permissions 
- Fixed some definitions and data types 
- Incremented file version

# 2026-07-09
## UPDATED
### [v. 1.1] | Decrypt
- Updated max length for data field
- Updated example value for component amount
- Added metadata for tags, contact url
- Updated currency list

# 2026-07-01
## ADDED
### Decrypt Rsource
- Added Decrypt resource file

## UPDATED
### Transactions Rsource
- Updated Transactions resource file with new format

# 2025-12-04
## UPDATED
### Access Token
- Added partner permission MER_PMT_SINGLE_USE to x-gp-partner-permissions-enum.

# 2025-09-11
## UPDATED
### Authentications
- Added empty string as valid enum for status_reason field
- Added acs_reference_number to GET single Authentications


# 2025-08-18
## ADDED
### Initiate Version 1 of YAML for all files

## UPDATED
### Authentications
- Update typo in enum to MORE_THAN_SIXTY_DAYS and added new object acct_info
### Payment Methods
- Added new field auto_updater for TAAS integration 
### Transactions
- Large set of updates to fields and examples

 # 2025-09-22

## UPDATED
### Authentications
- Fixing typo in payment_account_age_indicator field
- Updated all instances of MORE_THEN_SIXTY_DAYS enum to MORE_THAN_SIXTY_DAYS
- updating authentications yaml version to 1.2

# 2025-09-22

## UPDATED
### Authentications
- Marked order.time_created reference as mandatory 
- removed empty field in initiate request 
- fixed issue with payer.work_phone field not being used
- updating authentications yaml version to 1.3

# 2025-10-02

## UPDATED
### Access Token
- Updated min and max values for field seconds_to_expire

 # 2025-10-13

## UPDATED
### Authentications
- updated the min and max length for a couple of fields 
- Made challenge_return_url and three_ds_method_return_url required in initiate request
- updating authentications yaml version to 1.4

### Transactions
- Added a new field for recurring transactions in Mexico called contract_reference 
- Added new digital wallet enum CLICK_TO_PAY
- Fixed typo in payer_verifications
- added two new enums for device object
- updating transactions yaml version to 1.1
 # 2025-11-17

## UPDATED
### Authentications
- updated the description for empty status reason. 
- updating authentications yaml version
