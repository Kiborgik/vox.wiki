# Разница в конфиге

# Разница в коде, которую надо учитывать при апгрейде
`\libraries\chain\include\steemit\chain\util\reward.hpp`
`uint64_t get_rshare_reward( const comment_reward_context& ctx, const uint128_t head_block_num );`
добавлена переменная `const uint128_t head_block_num`
добавлена функция
> inline bool is_comment_payout_dust_vox( const price& p, uint64_t steem_payout )
> {
>    return to_sbd( p, asset( steem_payout, STEEM_SYMBOL ) ) < STEEMIT_MIN_PAYOUT_SBD_VOX;
> }

`\libraries\chain\util\reward.cpp`
`uint64_t get_rshare_reward( const comment_reward_context& ctx, const uint128_t head_block_num )`
добавлена переменная `const uint128_t head_block_num`
в самой функции проверку
> if( is_comment_payout_dust( ctx.current_steem_price, payout ) )
>       payout = 0;
заменили на
> if ( head_block_num < STEEMIT_BLOCK_CHANGE_MIN_PAYOUT ){
>       if( is_comment_payout_dust( ctx.current_steem_price, payout ) )
>          payout = 0;
>    } else {

>       if( is_comment_payout_dust_vox( ctx.current_steem_price, payout ) )
>          payout = 0;
>    }

`\libraries\chain\database.cpp`
добавлены проверки на те аккаунты которые успели воспользоваться багом отрицательного баланса
в `database::reindex` при открытии базы добавлен параметр `STEEMIT_INIT_SUPPLY`
`open( data_dir, shared_mem_dir, STEEMIT_INIT_SUPPLY, shared_file_size, chainbase::database::read_write );`
в `const share_type reward = util::get_rshare_reward( ctx, head_block_num() );`
добавлен параметр `head_block_num() `
расчет `sbd_steem` теперь выглядит так (в 2 раза больше награда чем была в стим)
`auto sbd_steem     = ( author_tokens * comment.percent_steem_dollars ) / ( STEEMIT_100_PERCENT ) ;`
добавлено формирование параметра эмиссии GOLD
`remain_gold_emission_in_blocks`

`\libraries\chain\steem_evaluator.cpp`
удалена возможность передачи steem_amount(базового токена)

`\libraries\chain\include\steemit\chain\global_property_object.hpp`
`sbd_print_rate = 0`
количество голосов регенерируемых за день
`vote_power_reserve_rate = 10`