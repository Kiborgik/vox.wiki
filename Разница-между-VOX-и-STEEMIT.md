# Разница в конфиге
## `\libraries\protocol\get_config.cpp`
* добавлен 
`result["STEEMIT_BLOCK_STOP_PRINT_SBD_1ST"] = STEEMIT_BLOCK_STOP_PRINT_SBD_1ST;`
## `\libraries\protocol\include\steemit\protocol\config.hpp`
### Переменные VOX
>       #define STEEMIT_BLOCK_STOP_PRINT_SBD_1ST 			2881000
>       #define STEEMIT_FUND_1						"fund.team"
>       #define STEEMIT_FUND_2						"fund.witnesses"
>       #define STEEMIT_FUND_3						"fund.common"
>       #define STEEMIT_AUCTION                                         "auction"
>       #define STEEMIT_VEST_FACTOR					uint64_t(1000000)
>       #define STEEMIT_BLOCK_CHANGE_MIN_PAYOUT			        345000
>       #define STEEMIT_MIN_PAYOUT_SBD_VOX				(asset(1,SBD_SYMBOL))

### Значение переменных отличных от STEEMIT
>       #define STEEMIT_CASHOUT_WINDOW_SECONDS          (60*60*24) /// 1 day
>       #define STEEMIT_INIT_PUBLIC_KEY_STR             "VOX8hTtrju54bpqTrhDWcTmEiLnSZ2Eb2E9xQW3keTtHajnm3May6"
>       #define STEEMIT_CHAIN_ID                        (fc::sha256::hash("voxxx"))
>       #define STEEM_SYMBOL  (uint64_t(3) | (uint64_t('V') << 8) | (uint64_t('O') << 16) | (uint64_t('X') << 24) ) ///< STEEM with 3 digits of precision
>       #define SBD_SYMBOL    (uint64_t(3) | (uint64_t('G') << 8) | (uint64_t('O') << 16) | (uint64_t('L') << 24) | (uint64_t('D') << 32) ) ///< STEEM Backed Dollars with 3 digits of precision
>       #define STMD_SYMBOL   (uint64_t(3) | (uint64_t('G') << 8) | (uint64_t('O') << 16) | (uint64_t('L') << 24) | (uint64_t('D') << 32) | (uint64_t('D') << 40) ) ///< STEEM Dollars with 3 digits of precision

>       #define STEEMIT_SYMBOL                          "VOX"
>       #define STEEMIT_ADDRESS_PREFIX                  "VOX"
>       #define STEEMIT_CASHOUT_WINDOW_SECONDS          (60*60*48)  ///must be 60*60*48 2 days
>       #define STEEMIT_SECOND_CASHOUT_WINDOW           (0) /// 30 days
>       #define STEEMIT_MAX_CASHOUT_WINDOW_SECONDS      (60*60) /// 2 weeks
>       #define STEEMIT_UPVOTE_LOCKOUT_HF17             (fc::minutes(1*5))

>       #define STEEMIT_ORIGINAL_MIN_ACCOUNT_CREATION_FEE  0
>       #define STEEMIT_MIN_ACCOUNT_CREATION_FEE           0
>       #define STEEMIT_OWNER_AUTH_HISTORY_TRACKING_START_BLOCK_NUM 1
>       #define STEEMIT_START_VESTING_BLOCK             (1)
>       #define STEEMIT_START_MINER_VOTING_BLOCK        (1)
>       #define STEEMIT_NUM_INIT_MINERS                 21
>       #define STEEMIT_VESTING_WITHDRAW_INTERVALS      1
>       #define STEEMIT_VESTING_WITHDRAW_INTERVAL_SECONDS (60*60*24*3) /// 1 week per interval
>       #define STEEMIT_VOTE_REGENERATION_SECONDS       (60*60*24) // 1 day
>       #define STEEMIT_POST_MAX_BANDWIDTH              (2*STEEMIT_100_PERCENT) // 4 posts per 1 days, average 1 every 12 hours
>       #define STEEMIT_MAX_ACCOUNT_WITNESS_VOTES       7
>       #define STEEMIT_DEFAULT_SBD_INTEREST_RATE       (0) ///< 10% APR

>       #define STEEMIT_INFLATION_RATE_START_PERCENT    (950) // Fixes block 7,000,000 to 9.5%
>       #define STEEMIT_CONTENT_REWARD_PERCENT          (60*STEEMIT_1_PERCENT) //75% of inflation, 7.125% inflation
>       #define STEEMIT_VESTING_FUND_PERCENT            (30*STEEMIT_1_PERCENT) //15% of inflation, 1.425% inflation
>       #define STEEMIT_BANDWIDTH_AVERAGE_WINDOW_SECONDS (60*60*24*1) ///< 1 week
>       #define STEEMIT_LIQUIDITY_TIMEOUT_SEC           (fc::seconds(0)) // After one week volume is set to 0
>       #define STEEMIT_MIN_PAYOUT_SBD                  (asset(1000,SBD_SYMBOL))
>       #define STEEMIT_INIT_SUPPLY                     int64_t(10000000000)
>       #define STEEMIT_SBD_INTEREST_COMPOUND_INTERVAL_SEC  (60*60*24)


# Разница в коде, которую надо учитывать при апгрейде
## `\libraries\chain\include\steemit\chain\util\reward.hpp`

в
`uint64_t get_rshare_reward( const comment_reward_context& ctx, const uint128_t head_block_num );`

добавлена переменная `const uint128_t head_block_num`

добавлена функция
`inline bool is_comment_payout_dust_vox( const price& p, uint64_t steem_payout )`


## `\libraries\chain\util\reward.cpp`

`uint64_t get_rshare_reward( const comment_reward_context& ctx, const uint128_t head_block_num )`

добавлена переменная `const uint128_t head_block_num`
в самой функции проверку

>       if( is_comment_payout_dust( ctx.current_steem_price, payout ) )
>       payout = 0;

заменили на

>       if ( head_block_num < STEEMIT_BLOCK_CHANGE_MIN_PAYOUT ){
>       if( is_comment_payout_dust( ctx.current_steem_price, payout ) )
>          payout = 0;
>       } else {
>       if( is_comment_payout_dust_vox( ctx.current_steem_price, payout ) )
>          payout = 0;
>       }

## `\libraries\chain\database.cpp`
добавлены проверки на те аккаунты которые успели воспользоваться багом отрицательного баланса

в `database::reindex` при открытии базы добавлен параметр `STEEMIT_INIT_SUPPLY`

в `const share_type reward = util::get_rshare_reward( ctx, head_block_num() );`

добавлен параметр `head_block_num() `

расчет `sbd_steem` теперь выглядит так (в 2 раза больше награда чем была в стим)

`auto sbd_steem     = ( author_tokens * comment.percent_steem_dollars ) / ( STEEMIT_100_PERCENT ) ;`

добавлено формирование параметра эмиссии GOLD
`remain_gold_emission_in_blocks`
>      if (dgp.head_block_number <= STEEMIT_BLOCK_STOP_PRINT_SBD_1ST)
>       {
>          dgp.sbd_print_rate = STEEMIT_100_PERCENT;
>       }
>       else 
>       {
>          dgp.sbd_print_rate = 0;
>       }
> 

## `\libraries\chain\steem_evaluator.cpp`
удалена возможность передачи `steem_amount`(базового токена)

## `\libraries\chain\include\steemit\chain\global_property_object.hpp`
`sbd_print_rate = 0`
количество голосов регенерируемых за день
`vote_power_reserve_rate = 10`

## `\libraries\plugins\witness\witness_plugin.cpp`
в расчете пропускной способности добавили `STEEMIT_VEST_FACTOR`

`has_bandwidth = ( account_vshares * max_virtual_bandwidth ) > ( account_average_bandwidth * total_vshares * STEEMIT_VEST_FACTOR);`

## `\libraries\protocol\include\steemit\protocol\authority.hpp`

`bool is_valid_account_name_for_vox_transfer (const string& name);`

## `\libraries\protocol\authority.cpp`

добавлена проверка на фонды
>       bool is_valid_account_name_for_vox_transfer ( const string& name)
>       {
>        if ((name.compare(STEEMIT_FUND_1) != 0) && (name.compare(STEEMIT_FUND_2) != 0) && (name.compare(STEEMIT_FUND_3) != 0) 
>        && (name.compare(STEEMIT_INIT_MINER_NAME) !=0)&& (name.compare(STEEMIT_AUCTION) !=0)) 
>        {
>         return false;
>        }
>        return true;
>       }

## `\libraries\protocol\include\steemit\protocol\steem_operations.hpp`
и
`\libraries\protocol\steem_operations.cpp`

запрет на передачу VOX `validate_account_for_vox_transfer` и удаление `steam_amount`

## `\libraries\wallet\include\steemit\wallet\wallet.hpp`
и
`\libraries\wallet\wallet.cpp`

удаление `steem_amount` и вывод для клиента эмиссии GOLD

`result["remain_gold_emission_in_blocks"] = dynamic_props.remain_gold_emission_in_blocks;`
