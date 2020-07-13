do_command

mysql_execute_command

switch (lex->sql_command) {

case SQLCOM_UPDATE:
Sql_cmd_update::execute

THD_STAGE_INFO(thd, stage_query_end);

trans_commit_stmt(thd);

res= ha_commit_trans(thd, FALSE)；


