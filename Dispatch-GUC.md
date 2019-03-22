Gucs in gpdb will be dispatched to QE from QD in a lazy mode. All the set_config_option will be the same as upstream and just update the GUC value locally. Flag guc_need_sync_session will be set to true when GUC value changed locally in a session. New Guc values will not be dispatched to QE until we encounter a query need to be dispatched.
Flag guc_need_sync is also introduce in struct SegmentDatabaseDescriptor. It indicates whether a specific QE need to sync GUCs. For new created gangs, guc_need_sync is the same value of guc_need_sync_session. If guc_need_sync is true, it will append changed GUC info into dispatched query_text. Once GUC is dispatched to QE, guc_need_sync is set to false. Later query dispatched to this QE doesn't need to resend the GUCs values.
For cached gangs, set_guc_config() will set the guc_need_sync flag to true in each idle QEs.
Since QEs may be cached for later reuse, 


with dispatch mode "DISPATCH_PARALLEL".  
Global bool variable guc_need_sync is used to indicate whether GUCs on QD changed but doesn't dispatched to corresponding QEs. 

buildGpQueryString
buildGpQueryString
buildGpDtxProtocolCommand


With two phase commit, One of QE failed, other QEs will AbortTransaction and reset the GUC value. So we could have the assumption that 

1. dispatch之前检查global flag 如果为true， 为所有cachedQE的local flag设置为true。
2. dispatch 每一个QE的时候检查local的flag， 决定是否需要dispatch GUCs.
3. dispatch成功将global flag 设置为false。
4. transaction commit 将local flag设置为false
5. Abort tranaction global flag设置为true
2. 