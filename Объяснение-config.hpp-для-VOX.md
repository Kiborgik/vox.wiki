* версия блокчейна
>     STEEMIT_BLOCKCHAIN_VERSION              ( version(0, 19, 11) )
* версия хардфорка
>     STEEMIT_BLOCKCHAIN_HARDFORK_VERSION     ( hardfork_version( STEEMIT_BLOCKCHAIN_VERSION ) )
* публичный ключ ВОКСа
>     STEEMIT_INIT_PUBLIC_KEY_STR             "VOX8hTtrju54bpqTrhDWcTmEiLnSZ2Eb2E9xQW3keTtHajnm3May6"
* ХЕШ сети ВОКСа
>     STEEMIT_CHAIN_ID                        (fc::sha256::hash("voxxx"))
* Точность токенов (количество знаков после запятой)
>     VESTS_SYMBOL  (uint64_t(6) | (uint64_t('V') << 8) | (uint64_t('E') << 16) | (uint64_t('S') << 24) | (uint64_t('T') << 32) | (uint64_t('S') << 40)) ///< VESTS with 6 digits of precision
>     STEEM_SYMBOL  (uint64_t(3) | (uint64_t('V') << 8) | (uint64_t('O') << 16) | (uint64_t('X') << 24) ) ///< STEEM with 3 digits of precision
>     SBD_SYMBOL    (uint64_t(3) | (uint64_t('G') << 8) | (uint64_t('O') << 16) | (uint64_t('L') << 24) | (uint64_t('D') << 32) ) ///< STEEM Backed Dollars with 3 digits of precision
>     STMD_SYMBOL   (uint64_t(3) | (uint64_t('G') << 8) | (uint64_t('O') << 16) | (uint64_t('L') << 24) | (uint64_t('D') << 32) | (uint64_t('D') << 40) ) ///< STEEM Dollars with 3 digits of precision
* Название сети
>     STEEMIT_SYMBOL                          "VOX"
>     STEEMIT_ADDRESS_PREFIX                  "VOX"
* Время старта сети
>     STEEMIT_GENESIS_TIME                    (fc::time_point_sec(1458835200))
>     STEEMIT_MINING_TIME                     (fc::time_point_sec(1458838800))
* Номер блока, после которого начинается эмиссия GOLD (подробнее в database.cpp)
>     STEEMIT_BLOCK_STOP_PRINT_SBD_1ST 			 2881000
* Временные окна для вывода
>     STEEMIT_CASHOUT_WINDOW_SECONDS_PRE_HF12 (60*60*24)    /// 1 day
>     STEEMIT_CASHOUT_WINDOW_SECONDS_PRE_HF17 (60*60*12)    /// 12 hours
>     STEEMIT_CASHOUT_WINDOW_SECONDS          (60*60*48)  ///must be 60*60*48 2 days
>     STEEMIT_SECOND_CASHOUT_WINDOW           (0) /// мгновенно
>     STEEMIT_MAX_CASHOUT_WINDOW_SECONDS      (60*60) /// 1 час
* Время восстановления голосов
>     STEEMIT_VOTE_CHANGE_LOCKOUT_PERIOD      (60*60*2)     /// 2 hours
>     STEEMIT_UPVOTE_LOCKOUT_HF7              (fc::minutes(1))
>     STEEMIT_UPVOTE_LOCKOUT_HF17             (fc::minutes(1*5))
* Минимальная комиссия на создание аккаунта (если на бирже не установлено)
>     STEEMIT_ORIGINAL_MIN_ACCOUNT_CREATION_FEE  0
>     STEEMIT_MIN_ACCOUNT_CREATION_FEE           0
* Восстановление аккаунтов
>     STEEMIT_OWNER_AUTH_RECOVERY_PERIOD                  fc::days(30)
>     STEEMIT_ACCOUNT_RECOVERY_REQUEST_EXPIRATION_PERIOD  fc::days(1)
>     STEEMIT_OWNER_UPDATE_LIMIT                          fc::minutes(60)
>     STEEMIT_OWNER_AUTH_HISTORY_TRACKING_START_BLOCK_NUM 1
* Генерация блоков
>     STEEMIT_BLOCK_INTERVAL                  3
>     STEEMIT_BLOCKS_PER_YEAR                 (365*24*60*60/STEEMIT_BLOCK_INTERVAL)
>     STEEMIT_BLOCKS_PER_DAY                  (24*60*60/STEEMIT_BLOCK_INTERVAL)
>     STEEMIT_START_VESTING_BLOCK             (1)
>     STEEMIT_START_MINER_VOTING_BLOCK        (1)
* Аккаунты фондов премейнинга
>     STEEMIT_FUND_1							"fund.team"
>     STEEMIT_FUND_2							"fund.witnesses"
>     STEEMIT_FUND_3							"fund.common"
>     STEEMIT_AUCTION                         "auction"
>     STEEMIT_INIT_MINER_NAME                 "initminer"
>     STEEMIT_NUM_INIT_MINERS                 21
>     STEEMIT_INIT_TIME                       (fc::time_point_sec());
* Максимально делегатов
>     STEEMIT_MAX_WITNESSES                   21
* Настройки делегатов
>     STEEMIT_MAX_VOTED_WITNESSES_HF0         19
>     STEEMIT_MAX_MINER_WITNESSES_HF0         1
>     STEEMIT_MAX_RUNNER_WITNESSES_HF0        1
>     STEEMIT_MAX_VOTED_WITNESSES_HF17        20
>     STEEMIT_MAX_MINER_WITNESSES_HF17        0
>     STEEMIT_MAX_RUNNER_WITNESSES_HF17       1
* Сколько нужно делегатов для поддержки хардфорка
>     STEEMIT_HARDFORK_REQUIRED_WITNESSES     17 // 17 of the 21 dpos witnesses (20 elected and 1 virtual time) required for hardfork. This guarantees 75% participation on all subsequent rounds.
* Время до устаревания транзикации
>     STEEMIT_MAX_TIME_UNTIL_EXPIRATION       (60*60) // seconds,  aka: 1 hour
* Максимальный размер записи в блок (в самом блокчейне ограничение стоит 8к)
>     STEEMIT_MAX_MEMO_SIZE                   2048
* Максимальная глубина рекурсии прокси (подробнее в реализации account_witness_proxy_evaluator::do_apply)
>     STEEMIT_MAX_PROXY_RECURSION_DEPTH       4
* Настройки депозита
>     STEEMIT_VESTING_WITHDRAW_INTERVALS_PRE_HF_16 104
>     STEEMIT_VESTING_WITHDRAW_INTERVALS      1
>     STEEMIT_VESTING_WITHDRAW_INTERVAL_SECONDS (60*60*24*3) /// 3 дня per interval
>     STEEMIT_MAX_WITHDRAW_ROUTES             10
>     STEEMIT_SAVINGS_WITHDRAW_TIME        	(fc::days(3))
>     STEEMIT_SAVINGS_WITHDRAW_REQUEST_LIMIT  100
* Настройки регенерации голосов
>     STEEMIT_VOTE_REGENERATION_SECONDS       (60*60*24) // 1 day
>     STEEMIT_MAX_VOTE_CHANGES                5
>     STEEMIT_REVERSE_AUCTION_WINDOW_SECONDS  (60*30) /// 30 minutes
>     STEEMIT_MIN_VOTE_INTERVAL_SEC           3
>     STEEMIT_VOTE_DUST_THRESHOLD             (50000000)
* Настройки времени ответа
>     STEEMIT_MIN_ROOT_COMMENT_INTERVAL       (fc::seconds(60*5)) // 5 minutes
>     STEEMIT_MIN_REPLY_INTERVAL              (fc::seconds(20)) // 20 seconds
* Настройки постов
>     STEEMIT_POST_AVERAGE_WINDOW             (60*60*24u) // 1 day
>     STEEMIT_POST_MAX_BANDWIDTH              (2*STEEMIT_100_PERCENT) // 4 posts per 1 days, average 1 every 12 hours
>     STEEMIT_POST_WEIGHT_CONSTANT            (uint64_t(STEEMIT_POST_MAX_BANDWIDTH) * STEEMIT_POST_MAX_BANDWIDTH)
* Количество возможных голосов за делегата на аккаунт
>     STEEMIT_MAX_ACCOUNT_WITNESS_VOTES       7
* Проценты
>     STEEMIT_100_PERCENT                     10000
>     STEEMIT_1_PERCENT                       (STEEMIT_100_PERCENT/100)
>     STEEMIT_1_TENTH_PERCENT                 (STEEMIT_100_PERCENT/1000)
* В ВОКСе не используется
>     STEEMIT_DEFAULT_SBD_INTEREST_RATE       (0) ///< 10% APR
* Настройки модели инфляции
>     STEEMIT_INFLATION_RATE_START_PERCENT    (950) // Fixes block 7,000,000 to 9.5%
>     STEEMIT_INFLATION_RATE_STOP_PERCENT     (95) // 0.95%
>     STEEMIT_INFLATION_NARROWING_PERIOD      (250000) // Narrow 0.01% every 250k blocks
>     STEEMIT_CONTENT_REWARD_PERCENT          (60*STEEMIT_1_PERCENT) //60% of inflation 
>     STEEMIT_VESTING_FUND_PERCENT            (30*STEEMIT_1_PERCENT) //30% of inflation
* Настройки майнинга (в ВОКСЕ не используется)
>     STEEMIT_MINER_PAY_PERCENT               (STEEMIT_1_PERCENT) // 1%
>     STEEMIT_MIN_RATION                      100000
>     STEEMIT_MAX_RATION_DECAY_RATE           (1000000)
>     STEEMIT_FREE_TRANSACTIONS_WITH_NEW_ACCOUNT 100
* Настройки пропускной способности
>     STEEMIT_BANDWIDTH_AVERAGE_WINDOW_SECONDS (60*60*24*1) ///< 1 week
>     STEEMIT_BANDWIDTH_PRECISION             (uint64_t(1000000)) ///< 1 million
>     STEEMIT_MAX_COMMENT_DEPTH_PRE_HF17      6
>     STEEMIT_MAX_COMMENT_DEPTH               0xffff // 64k
>     STEEMIT_SOFT_MAX_COMMENT_DEPTH          0xff // 255
* В ВОКСе увеличена пропускная способность из-за начального премайнинга для фондов
>     STEEMIT_VEST_FACTOR						uint64_t(1000000)		
* Максимальное значение до которого может расти reserve ratio для алгоритма консенсуса делегатов
>     STEEMIT_MAX_RESERVE_RATIO               (20000)
* Настройки создания аккаунтов с делегатством (подробнее в steam_evalutor.cpp)
>     STEEMIT_CREATE_ACCOUNT_WITH_STEEM_MODIFIER 30
>     STEEMIT_CREATE_ACCOUNT_DELEGATION_RATIO    5
>     STEEMIT_CREATE_ACCOUNT_DELEGATION_TIME     fc::days(30)
* Настройки майнинга, в ВОКСе не используется
>     STEEMIT_MINING_REWARD                   asset( 1000, STEEM_SYMBOL )
>     STEEMIT_EQUIHASH_N                      140
>     STEEMIT_EQUIHASH_K                      6
* Настройки ликвидности (не используется)
>     STEEMIT_LIQUIDITY_TIMEOUT_SEC           (fc::seconds(0)) // After one week volume is set to 0
>     STEEMIT_MIN_LIQUIDITY_REWARD_PERIOD_SEC (fc::seconds(60)) // 1 minute required on books to receive volume
>     STEEMIT_LIQUIDITY_REWARD_PERIOD_SEC     (60*60)
>     STEEMIT_LIQUIDITY_REWARD_BLOCKS         (STEEMIT_LIQUIDITY_REWARD_PERIOD_SEC/STEEMIT_BLOCK_INTERVAL)
>     STEEMIT_MIN_LIQUIDITY_REWARD            (asset( 1000*STEEMIT_LIQUIDITY_REWARD_BLOCKS, STEEM_SYMBOL )) // Minumum reward to be paid out to liquidity providers
* Минимальные награды за деятельность
>     STEEMIT_MIN_CONTENT_REWARD              STEEMIT_MINING_REWARD
>     STEEMIT_MIN_CURATE_REWARD               STEEMIT_MINING_REWARD
>     STEEMIT_MIN_PRODUCER_REWARD             STEEMIT_MINING_REWARD
>     STEEMIT_MIN_POW_REWARD                  STEEMIT_MINING_REWARD
* Вызов аккаунта
>     STEEMIT_ACTIVE_CHALLENGE_FEE            asset( 2000, STEEM_SYMBOL )
>     STEEMIT_OWNER_CHALLENGE_FEE             asset( 30000, STEEM_SYMBOL )
>     STEEMIT_ACTIVE_CHALLENGE_COOLDOWN       fc::days(1)
>     STEEMIT_OWNER_CHALLENGE_COOLDOWN        fc::days(1)

>     STEEMIT_POST_REWARD_FUND_NAME           ("post")
>     STEEMIT_COMMENT_REWARD_FUND_NAME        ("comment")
>     STEEMIT_RECENT_RSHARES_DECAY_RATE_HF17  (fc::days(30))
>     STEEMIT_RECENT_RSHARES_DECAY_RATE_HF19  (fc::days(15))
>     STEEMIT_CONTENT_CONSTANT_HF0            (uint128_t(uint64_t(2000000000000ll)))
// note, if redefining these constants make sure calculate_claims doesn't overflow

// 5ccc e802 de5f
// int(expm1( log1p( 1 ) / BLOCKS_PER_YEAR ) * 2**>     STEEMIT_APR_PERCENT_SHIFT_PER_BLOCK / 100000 + 0.5)
// we use 100000 here instead of 10000 because we end up creating an additional 9x for vesting
>     STEEMIT_APR_PERCENT_MULTIPLY_PER_BLOCK          ( (uint64_t( 0x5ccc ) << 0x20) \
                                                        | (uint64_t( 0xe802 ) << 0x10) \
                                                        | (uint64_t( 0xde5f )        ) \
                                                        )
// chosen to be the maximal value such that >     STEEMIT_APR_PERCENT_MULTIPLY_PER_BLOCK * 2**64 * 100000 < 2**128
>     STEEMIT_APR_PERCENT_SHIFT_PER_BLOCK             87

>     STEEMIT_APR_PERCENT_MULTIPLY_PER_ROUND          ( (uint64_t( 0x79cc ) << 0x20 ) \
                                                        | (uint64_t( 0xf5c7 ) << 0x10 ) \
                                                        | (uint64_t( 0x3480 )         ) \
                                                        )

>     STEEMIT_APR_PERCENT_SHIFT_PER_ROUND             83

// We have different constants for hourly rewards
// i.e. hex(int(math.expm1( math.log1p( 1 ) / HOURS_PER_YEAR ) * 2**STEEMIT_APR_PERCENT_SHIFT_PER_HOUR / 100000 + 0.5))
>     STEEMIT_APR_PERCENT_MULTIPLY_PER_HOUR           ( (uint64_t( 0x6cc1 ) << 0x20) \
                                                        | (uint64_t( 0x39a1 ) << 0x10) \
                                                        | (uint64_t( 0x5cbd )        ) \
                                                        )

// chosen to be the maximal value such that >     STEEMIT_APR_PERCENT_MULTIPLY_PER_HOUR * 2**64 * 100000 < 2**128
>     STEEMIT_APR_PERCENT_SHIFT_PER_HOUR              77

// These constants add up to GRAPHENE_100_PERCENT.  Each GRAPHENE_1_PERCENT is equivalent to 1% per year APY
// *including the corresponding 9x vesting rewards*
>     STEEMIT_CURATE_APR_PERCENT              3875
>     STEEMIT_CONTENT_APR_PERCENT             3875
>     STEEMIT_LIQUIDITY_APR_PERCENT            750
>     STEEMIT_PRODUCER_APR_PERCENT             750
>     STEEMIT_POW_APR_PERCENT                  750

>     STEEMIT_MIN_PAYOUT_SBD                  (asset(1000,SBD_SYMBOL))
>     STEEMIT_BLOCK_CHANGE_MIN_PAYOUT			345000
>     STEEMIT_MIN_PAYOUT_SBD_VOX				(asset(1,SBD_SYMBOL))

>     STEEMIT_SBD_STOP_PERCENT                (5*STEEMIT_1_PERCENT ) // Stop printing SBD at 5% Market Cap
>     STEEMIT_SBD_START_PERCENT               (2*STEEMIT_1_PERCENT) // Start reducing printing of SBD at 2% Market Cap

>     STEEMIT_MIN_ACCOUNT_NAME_LENGTH          3
>     STEEMIT_MAX_ACCOUNT_NAME_LENGTH         16

>     STEEMIT_MIN_PERMLINK_LENGTH             0
>     STEEMIT_MAX_PERMLINK_LENGTH             256
>     STEEMIT_MAX_WITNESS_URL_LENGTH          2048

>     STEEMIT_INIT_SUPPLY                     int64_t(10000000000)
>     STEEMIT_MAX_SHARE_SUPPLY                int64_t(1000000000000000ll)
>     STEEMIT_MAX_SIG_CHECK_DEPTH             2

>     STEEMIT_MIN_TRANSACTION_SIZE_LIMIT      1024
>     STEEMIT_SECONDS_PER_YEAR                (uint64_t(60*60*24*365ll))

>     STEEMIT_SBD_INTEREST_COMPOUND_INTERVAL_SEC  (60*60*24)
>     STEEMIT_MAX_TRANSACTION_SIZE            (1024*64)
>     STEEMIT_MIN_BLOCK_SIZE_LIMIT            (STEEMIT_MAX_TRANSACTION_SIZE)
>     STEEMIT_MAX_BLOCK_SIZE                  (STEEMIT_MAX_TRANSACTION_SIZE*STEEMIT_BLOCK_INTERVAL*2000)
>     STEEMIT_MIN_BLOCK_SIZE                  115
>     STEEMIT_BLOCKS_PER_HOUR                 (60*60/STEEMIT_BLOCK_INTERVAL)
>     STEEMIT_FEED_INTERVAL_BLOCKS            (STEEMIT_BLOCKS_PER_HOUR)
>     STEEMIT_FEED_HISTORY_WINDOW_PRE_HF_16   (24*7) /// 7 days * 24 hours per day
>     STEEMIT_FEED_HISTORY_WINDOW             (12*7) // 3.5 days
>     STEEMIT_MAX_FEED_AGE_SECONDS            (60*60*24*7) // 7 days
>     STEEMIT_MIN_FEEDS                       (STEEMIT_MAX_WITNESSES/3) /// protects the network from conversions before price has been established
>     STEEMIT_CONVERSION_DELAY_PRE_HF_16      (fc::days(7))
>     STEEMIT_CONVERSION_DELAY                (fc::hours(STEEMIT_FEED_HISTORY_WINDOW)) //3.5 day conversion

>     STEEMIT_MIN_UNDO_HISTORY                10
>     STEEMIT_MAX_UNDO_HISTORY                10000

>     STEEMIT_MIN_TRANSACTION_EXPIRATION_LIMIT (STEEMIT_BLOCK_INTERVAL * 5) // 5 transactions per block
>     STEEMIT_BLOCKCHAIN_PRECISION            uint64_t( 1000 )

>     STEEMIT_BLOCKCHAIN_PRECISION_DIGITS     3
>     STEEMIT_MAX_INSTANCE_ID                 (uint64_t(-1)>>16)
/** NOTE: making this a power of 2 (say 2^15) would greatly accelerate fee calcs */
>     STEEMIT_MAX_AUTHORITY_MEMBERSHIP        10
>     STEEMIT_MAX_ASSET_WHITELIST_AUTHORITIES 10
>     STEEMIT_MAX_URL_LENGTH                  127

>     STEEMIT_IRREVERSIBLE_THRESHOLD          (75 * STEEMIT_1_PERCENT)

>     VIRTUAL_SCHEDULE_LAP_LENGTH  ( fc::uint128(uint64_t(-1)) )
>     VIRTUAL_SCHEDULE_LAP_LENGTH2 ( fc::uint128::max_value() )

/**
 *  Reserved Account IDs with special meaning
 */
///@{
/// Represents the current witnesses
>     STEEMIT_MINER_ACCOUNT                   "miners"
/// Represents the canonical account with NO authority (nobody can access funds in null account)
>     STEEMIT_NULL_ACCOUNT                    "null"
/// Represents the canonical account with WILDCARD authority (anybody can access funds in temp account)
>     STEEMIT_TEMP_ACCOUNT                    "temp"
/// Represents the canonical account for specifying you will vote for directly (as opposed to a proxy)
>     STEEMIT_PROXY_TO_SELF_ACCOUNT           ""
/// Represents the canonical root post parent account
>     STEEMIT_ROOT_POST_PARENT                (account_name_type())
///@}
