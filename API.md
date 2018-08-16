# Адресса для API
* `https://vox.community:9000` (не работает через curl)
* `ws://vox.community:8090`
# blockchain
* Один из способов быстро узнать текущий API блокчейна
> root@kiborgik:/home/kiborgik/vox/programs/js_operation_serializer# ./js_operation_serializer

> ChainTypes.operations=
>     steemit_protocol::vote: 0
>     steemit_protocol::comment: 1
>     steemit_protocol::transfer: 2
>     steemit_protocol::transfer_to_vesting: 3
>     steemit_protocol::withdraw_vesting: 4
>     steemit_protocol::limit_order_create: 5
>     steemit_protocol::limit_order_cancel: 6
>     steemit_protocol::feed_publish: 7
>     steemit_protocol::convert: 8
>     steemit_protocol::account_create: 9
>     steemit_protocol::account_update: 10
>     steemit_protocol::witness_update: 11
>     steemit_protocol::account_witness_vote: 12
>     steemit_protocol::account_witness_proxy: 13
>     steemit_protocol::pow: 14
>     steemit_protocol::custom: 15
>     steemit_protocol::report_over_production: 16
>     steemit_protocol::delete_comment: 17
>     steemit_protocol::custom_json: 18
>     steemit_protocol::comment_options: 19
>     steemit_protocol::set_withdraw_vesting_route: 20
>     steemit_protocol::limit_order_create2: 21
>     steemit_protocol::challenge_authority: 22
>     steemit_protocol::prove_authority: 23
>     steemit_protocol::request_account_recovery: 24
>     steemit_protocol::recover_account: 25
>     steemit_protocol::change_recovery_account: 26
>     steemit_protocol::escrow_transfer: 27
>     steemit_protocol::escrow_dispute: 28
>     steemit_protocol::escrow_release: 29
>     steemit_protocol::pow2: 30
>     steemit_protocol::escrow_approve: 31
>     steemit_protocol::transfer_to_savings: 32
>     steemit_protocol::transfer_from_savings: 33
>     steemit_protocol::cancel_transfer_from_savings: 34
>     steemit_protocol::custom_binary: 35
>     steemit_protocol::decline_voting_rights: 36
>     steemit_protocol::reset_account: 37
>     steemit_protocol::set_reset_account: 38
>     steemit_protocol::claim_reward_balance: 39
>     steemit_protocol::delegate_vesting_shares: 40
>     steemit_protocol::account_create_with_delegation: 41
>     steemit_protocol::fill_convert_request: 42
>     steemit_protocol::author_reward: 43
>     steemit_protocol::curation_reward: 44
>     steemit_protocol::comment_reward: 45
>     steemit_protocol::liquidity_reward: 46
>     steemit_protocol::interest: 47
>     steemit_protocol::fill_vesting_withdraw: 48
>     steemit_protocol::fill_order: 49
>     steemit_protocol::shutdown_witness: 50
>     steemit_protocol::fill_transfer_from_savings: 51
>     steemit_protocol::hardfork: 52
>     steemit_protocol::comment_payout_update: 53
>     steemit_protocol::return_vesting_delegation: 54
>     steemit_protocol::comment_benefactor_reward: 55
>     steemit_protocol::producer_reward: 56

> steemit_protocol_signed_transaction = new Serializer(
>     "steemit_protocol_signed_transaction"
>     ref_block_num: uint16
>     ref_block_prefix: uint32
>     expiration: time_point_sec
>     operations: array operation
>     extensions: set future_extensions
>     signatures: array bytes 65
> )

> steemit_protocol_signed_block = new Serializer(
>     "steemit_protocol_signed_block"
>     previous: bytes 20
>     timestamp: time_point_sec
>     witness: string
>     transaction_merkle_root: bytes 20
>     extensions: set static_variant [
>     steemit_void
>     steemit_protocol::version
>     steemit_protocol::hardfork_version_vote
> ]
>     witness_signature: bytes 65
>     transactions: array steemit_protocol::signed_transaction
> )

> steemit_protocol_block_header = new Serializer(
>     "steemit_protocol_block_header"
>     previous: bytes 20
>     timestamp: time_point_sec
>     witness: string
>     transaction_merkle_root: bytes 20
>     extensions: set static_variant [
>     steemit_void
>     steemit_protocol::version
>     steemit_protocol::hardfork_version_vote
> ]
> )

> steemit_protocol_signed_block_header = new Serializer(
>     "steemit_protocol_signed_block_header"
>     previous: bytes 20
>     timestamp: time_point_sec
>     witness: string
>     transaction_merkle_root: bytes 20
>     extensions: set static_variant [
>     steemit_void
>     steemit_protocol::version
>     steemit_protocol::hardfork_version_vote
> ]
>     witness_signature: bytes 65
> )

> steemit_protocol_vote = new Serializer(
>     "steemit_protocol_vote"
>     voter: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     author: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     permlink: string
>     weight: int16
> )

> steemit_protocol_comment = new Serializer(
>     "steemit_protocol_comment"
>     parent_author: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     parent_permlink: string
>     author: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     permlink: string
>     title: string
>     body: string
>     json_metadata: string
> )

> steemit_protocol_asset = new Serializer(
>     "steemit_protocol_asset"
>     amount: int64
>     symbol: uint64
> )

> steemit_protocol_transfer = new Serializer(
>     "steemit_protocol_transfer"
>     from: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     to: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     amount: steemit_protocol::asset
>     memo: string
> )

> steemit_protocol_transfer_to_vesting = new Serializer(
>     "steemit_protocol_transfer_to_vesting"
>     from: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     to: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     amount: steemit_protocol::asset
> )

> steemit_protocol_withdraw_vesting = new Serializer(
>     "steemit_protocol_withdraw_vesting"
>     account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     vesting_shares: steemit_protocol::asset
> )

> steemit_protocol_limit_order_create = new Serializer(
>     "steemit_protocol_limit_order_create"
>     owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     orderid: uint32
>     amount_to_sell: steemit_protocol::asset
>     min_to_receive: steemit_protocol::asset
>     fill_or_kill: bool
>     expiration: time_point_sec
> )

> steemit_protocol_limit_order_cancel = new Serializer(
>     "steemit_protocol_limit_order_cancel"
>     owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     orderid: uint32
> )

> steemit_protocol_price = new Serializer(
>     "steemit_protocol_price"
>     base: steemit_protocol::asset
>     quote: steemit_protocol::asset
> )

> steemit_protocol_feed_publish = new Serializer(
>     "steemit_protocol_feed_publish"
>     publisher: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     exchange_rate: steemit_protocol::price
> )

> steemit_protocol_convert = new Serializer(
>     "steemit_protocol_convert"
>     owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     requestid: uint32
>     amount: steemit_protocol::asset
> )

> steemit_protocol_authority = new Serializer(
>     "steemit_protocol_authority"
>     weight_threshold: uint32
>     account_auths: map (14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE), (uint16)
>     key_auths: map (steemit_protocol::public_key), (uint16)
> )

> steemit_protocol_public_key = new Serializer(
>     "steemit_protocol_public_key"
>     key_data: bytes 33
> )

> steemit_protocol_account_create = new Serializer(
>     "steemit_protocol_account_create"
>     fee: steemit_protocol::asset
>     creator: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     new_account_name: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     owner: steemit_protocol::authority
>     active: steemit_protocol::authority
>     posting: steemit_protocol::authority
>     memo_key: steemit_protocol::public_key
>     json_metadata: string
> )

> steemit_protocol_account_update = new Serializer(
>     "steemit_protocol_account_update"
>     account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     owner: optional steemit_protocol::authority
>     active: optional steemit_protocol::authority
>     posting: optional steemit_protocol::authority
>     memo_key: steemit_protocol::public_key
>     json_metadata: string
> )

> steemit_protocol_chain_properties = new Serializer(
>     "steemit_protocol_chain_properties"
>     account_creation_fee: steemit_protocol::asset
>     maximum_block_size: uint32
>     sbd_interest_rate: uint16
> )

> steemit_protocol_witness_update = new Serializer(
>     "steemit_protocol_witness_update"
>     owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     url: string
>     block_signing_key: steemit_protocol::public_key
>     props: steemit_protocol::chain_properties
>     fee: steemit_protocol::asset
> )

> steemit_protocol_account_witness_vote = new Serializer(
>     "steemit_protocol_account_witness_vote"
>     account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     witness: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     approve: bool
> )

> steemit_protocol_account_witness_proxy = new Serializer(
>     "steemit_protocol_account_witness_proxy"
>     account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     proxy: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
> )

> steemit_protocol_pow = new Serializer(
>     "steemit_protocol_pow"
>     worker: steemit_protocol::public_key
>     input: bytes 32
>     signature: bytes 65
>     work: bytes 32
> )

> steemit_protocol_custom = new Serializer(
>     "steemit_protocol_custom"
>     required_auths: set 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     id: uint16
>     data: bytes()
> )

> steemit_protocol_report_over_production = new Serializer(
>     "steemit_protocol_report_over_production"
>     reporter: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     first_block: steemit_protocol::signed_block_header
>     second_block: steemit_protocol::signed_block_header
> )

> steemit_protocol_delete_comment = new Serializer(
>     "steemit_protocol_delete_comment"
>     author: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     permlink: string
> )

> steemit_protocol_custom_json = new Serializer(
>     "steemit_protocol_custom_json"
>     required_auths: set 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     required_posting_auths: set 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     id: string
>     json: string
> )

> steemit_protocol_comment_options = new Serializer(
>     "steemit_protocol_comment_options"
>     author: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     permlink: string
>     max_accepted_payout: steemit_protocol::asset
>     percent_steem_dollars: uint16
>     allow_votes: bool
>     allow_curation_rewards: bool
>     extensions: set static_variant [
>     steemit_protocol::comment_payout_beneficiaries
> ]
> )

> steemit_protocol_set_withdraw_vesting_route = new Serializer(
>     "steemit_protocol_set_withdraw_vesting_route"
>     from_account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     to_account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     percent: uint16
>     auto_vest: bool
> )

> steemit_protocol_limit_order_create2 = new Serializer(
>     "steemit_protocol_limit_order_create2"
>     owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     orderid: uint32
>     amount_to_sell: steemit_protocol::asset
>     exchange_rate: steemit_protocol::price
>     fill_or_kill: bool
>     expiration: time_point_sec
> )

> steemit_protocol_challenge_authority = new Serializer(
>     "steemit_protocol_challenge_authority"
>     challenger: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     challenged: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     require_owner: bool
> )

> steemit_protocol_prove_authority = new Serializer(
>     "steemit_protocol_prove_authority"
>     challenged: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     require_owner: bool
> )

> steemit_protocol_request_account_recovery = new Serializer(
>     "steemit_protocol_request_account_recovery"
>     recovery_account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     account_to_recover: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     new_owner_authority: steemit_protocol::authority
>     extensions: set future_extensions
> )

> steemit_protocol_recover_account = new Serializer(
>     "steemit_protocol_recover_account"
>     account_to_recover: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     new_owner_authority: steemit_protocol::authority
>     recent_owner_authority: steemit_protocol::authority
>     extensions: set future_extensions
> )

> steemit_protocol_change_recovery_account = new Serializer(
>     "steemit_protocol_change_recovery_account"
>     account_to_recover: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     new_recovery_account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     extensions: set future_extensions
> )

> steemit_protocol_escrow_transfer = new Serializer(
>     "steemit_protocol_escrow_transfer"
>     from: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     to: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     sbd_amount: steemit_protocol::asset
>     escrow_id: uint32
>     agent: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     fee: steemit_protocol::asset
>     json_meta: string
>     ratification_deadline: time_point_sec
>     escrow_expiration: time_point_sec
> )

> steemit_protocol_escrow_dispute = new Serializer(
>     "steemit_protocol_escrow_dispute"
>     from: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     to: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     agent: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     who: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     escrow_id: uint32
> )

> steemit_protocol_escrow_release = new Serializer(
>     "steemit_protocol_escrow_release"
>     from: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     to: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     agent: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     who: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     receiver: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     escrow_id: uint32
>     sbd_amount: steemit_protocol::asset
> )

> steemit_protocol_pow2_input = new Serializer(
>     "steemit_protocol_pow2_input"
>     worker_account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     prev_block: bytes 20
>     nonce: uint64
> )

> steemit_protocol_pow2 = new Serializer(
>     "steemit_protocol_pow2"
>     input: steemit_protocol::pow2_input
>     pow_summary: uint32
> )

> equihash_proof = new Serializer(
>     "equihash_proof"
>     n: uint32
>     k: uint32
>     seed: bytes 32
>     inputs: array uint32
> )

> steemit_protocol_equihash_pow = new Serializer(
>     "steemit_protocol_equihash_pow"
>     input: steemit_protocol::pow2_input
>     proof: equihash_proof
>     prev_block: bytes 20
>     pow_summary: uint32
> )

> static_variant [
>     steemit_protocol::pow2
>     steemit_protocol::equihash_pow
> ] = static_variant [
>     steemit_protocol::pow2
>     steemit_protocol::equihash_pow
> ]

> steemit_protocol_escrow_approve = new Serializer(
>     "steemit_protocol_escrow_approve"
>     from: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     to: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     agent: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     who: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     escrow_id: uint32
>     approve: bool
> )

> steemit_protocol_transfer_to_savings = new Serializer(
>     "steemit_protocol_transfer_to_savings"
>     from: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     to: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     amount: steemit_protocol::asset
>     memo: string
> )

> steemit_protocol_transfer_from_savings = new Serializer(
>     "steemit_protocol_transfer_from_savings"
>     from: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     request_id: uint32
>     to: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     amount: steemit_protocol::asset
>     memo: string
> )

> steemit_protocol_cancel_transfer_from_savings = new Serializer(
>     "steemit_protocol_cancel_transfer_from_savings"
>     from: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     request_id: uint32
> )

> steemit_protocol_custom_binary = new Serializer(
>     "steemit_protocol_custom_binary"
>     required_owner_auths: set 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     required_active_auths: set 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     required_posting_auths: set 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     required_auths: array steemit_protocol::authority
>     id: string
>     data: bytes()
> )

> steemit_protocol_decline_voting_rights = new Serializer(
>     "steemit_protocol_decline_voting_rights"
>     account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     decline: bool
> )

> steemit_protocol_reset_account = new Serializer(
>     "steemit_protocol_reset_account"
>     reset_account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     account_to_reset: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     new_owner_authority: steemit_protocol::authority
> )

> steemit_protocol_set_reset_account = new Serializer(
>     "steemit_protocol_set_reset_account"
>     account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     current_reset_account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     reset_account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
> )

> steemit_protocol_claim_reward_balance = new Serializer(
>     "steemit_protocol_claim_reward_balance"
>     account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     reward_steem: steemit_protocol::asset
>     reward_sbd: steemit_protocol::asset
>     reward_vests: steemit_protocol::asset
> )

> steemit_protocol_delegate_vesting_shares = new Serializer(
>     "steemit_protocol_delegate_vesting_shares"
>     delegator: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     delegatee: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     vesting_shares: steemit_protocol::asset
> )

> steemit_protocol_account_create_with_delegation = new Serializer(
>     "steemit_protocol_account_create_with_delegation"
>     fee: steemit_protocol::asset
>     delegation: steemit_protocol::asset
>     creator: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     new_account_name: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     owner: steemit_protocol::authority
>     active: steemit_protocol::authority
>     posting: steemit_protocol::authority
>     memo_key: steemit_protocol::public_key
>     json_metadata: string
>     extensions: set future_extensions
> )

> steemit_protocol_fill_convert_request = new Serializer(
>     "steemit_protocol_fill_convert_request"
>     owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     requestid: uint32
>     amount_in: steemit_protocol::asset
>     amount_out: steemit_protocol::asset
> )

> steemit_protocol_author_reward = new Serializer(
>     "steemit_protocol_author_reward"
>     author: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     permlink: string
>     sbd_payout: steemit_protocol::asset
>     steem_payout: steemit_protocol::asset
>     vesting_payout: steemit_protocol::asset
> )

> steemit_protocol_curation_reward = new Serializer(
>     "steemit_protocol_curation_reward"
>     curator: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     reward: steemit_protocol::asset
>     comment_author: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     comment_permlink: string
> )

> steemit_protocol_comment_reward = new Serializer(
>     "steemit_protocol_comment_reward"
>     author: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     permlink: string
>     payout: steemit_protocol::asset
> )

> steemit_protocol_liquidity_reward = new Serializer(
>     "steemit_protocol_liquidity_reward"
>     owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     payout: steemit_protocol::asset
> )

> steemit_protocol_interest = new Serializer(
>     "steemit_protocol_interest"
>     owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     interest: steemit_protocol::asset
> )

> steemit_protocol_fill_vesting_withdraw = new Serializer(
>     "steemit_protocol_fill_vesting_withdraw"
>     from_account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     to_account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     withdrawn: steemit_protocol::asset
>     deposited: steemit_protocol::asset
> )

> steemit_protocol_fill_order = new Serializer(
>     "steemit_protocol_fill_order"
>     current_owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     current_orderid: uint32
>     current_pays: steemit_protocol::asset
>     open_owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     open_orderid: uint32
>     open_pays: steemit_protocol::asset
> )

> steemit_protocol_shutdown_witness = new Serializer(
>     "steemit_protocol_shutdown_witness"
>     owner: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
> )

> steemit_protocol_fill_transfer_from_savings = new Serializer(
>     "steemit_protocol_fill_transfer_from_savings"
>     from: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     to: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     amount: steemit_protocol::asset
>     request_id: uint32
>     memo: string
> )

> steemit_protocol_hardfork = new Serializer(
>     "steemit_protocol_hardfork"
>     hardfork_id: uint32
> )

> steemit_protocol_comment_payout_update = new Serializer(
>     "steemit_protocol_comment_payout_update"
>     author: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     permlink: string
> )

> steemit_protocol_return_vesting_delegation = new Serializer(
>     "steemit_protocol_return_vesting_delegation"
>     account: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     vesting_shares: steemit_protocol::asset
> )

> steemit_protocol_comment_benefactor_reward = new Serializer(
>     "steemit_protocol_comment_benefactor_reward"
>     benefactor: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     author: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     permlink: string
>     reward: steemit_protocol::asset
> )

> steemit_protocol_producer_reward = new Serializer(
>     "steemit_protocol_producer_reward"
>     producer: 14static_variantIJN7steemit8protocol12fixed_stringINS_7uint128EEEEEE
>     vesting_shares: steemit_protocol::asset
> )

> operation = static_variant [
>     steemit_protocol::vote
>     steemit_protocol::comment
>     steemit_protocol::transfer
>     steemit_protocol::transfer_to_vesting
>     steemit_protocol::withdraw_vesting
>     steemit_protocol::limit_order_create
>     steemit_protocol::limit_order_cancel
>     steemit_protocol::feed_publish
>     steemit_protocol::convert
>     steemit_protocol::account_create
>     steemit_protocol::account_update
>     steemit_protocol::witness_update
>     steemit_protocol::account_witness_vote
>     steemit_protocol::account_witness_proxy
>     steemit_protocol::pow
>     steemit_protocol::custom
>     steemit_protocol::report_over_production
>     steemit_protocol::delete_comment
>     steemit_protocol::custom_json
>     steemit_protocol::comment_options
>     steemit_protocol::set_withdraw_vesting_route
>     steemit_protocol::limit_order_create2
>     steemit_protocol::challenge_authority
>     steemit_protocol::prove_authority
>     steemit_protocol::request_account_recovery
>     steemit_protocol::recover_account
>     steemit_protocol::change_recovery_account
>     steemit_protocol::escrow_transfer
>     steemit_protocol::escrow_dispute
>     steemit_protocol::escrow_release
>     steemit_protocol::pow2
>     steemit_protocol::escrow_approve
>     steemit_protocol::transfer_to_savings
>     steemit_protocol::transfer_from_savings
>     steemit_protocol::cancel_transfer_from_savings
>     steemit_protocol::custom_binary
>     steemit_protocol::decline_voting_rights
>     steemit_protocol::reset_account
>     steemit_protocol::set_reset_account
>     steemit_protocol::claim_reward_balance
>     steemit_protocol::delegate_vesting_shares
>     steemit_protocol::account_create_with_delegation
>     steemit_protocol::fill_convert_request
>     steemit_protocol::author_reward
>     steemit_protocol::curation_reward
>     steemit_protocol::comment_reward
>     steemit_protocol::liquidity_reward
>     steemit_protocol::interest
>     steemit_protocol::fill_vesting_withdraw
>     steemit_protocol::fill_order
>     steemit_protocol::shutdown_witness
>     steemit_protocol::fill_transfer_from_savings
>     steemit_protocol::hardfork
>     steemit_protocol::comment_payout_update
>     steemit_protocol::return_vesting_delegation
>     steemit_protocol::comment_benefactor_reward
>     steemit_protocol::producer_reward
> ]

> steemit_protocol_transaction = new Serializer(
>     "steemit_protocol_transaction"
>     ref_block_num: uint16
>     ref_block_prefix: uint32
>     expiration: time_point_sec
>     operations: array operation
>     extensions: set future_extensions
> )


# cli_wallet
# plugins
# tests