<table>
<thead>
<tr>
<th align="center">functions</th>
<th>events</th>
<th>links</th>
<th>topics</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><b>PoolTransfer</b></td>
<td align="left"><pre>
       NewPoolCreated (uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
       PoolTransferred(uint256 PoolId, address NewOwner, address OldOwner)</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0xf0617971a2bf135a0f3c739ff07c19162a2312b78844e0021707a203905c60f2#eventlog">PoolTransferred</a></td>
<td>
    NewPoolCreated: 0x80ac7a24d80a7c119bd7e6e40364d3cfd66623092283dfabee4584c4f536488b
    PoolTransferred: 0x254ab6e294cefd2a113eac7224da6e43aa4bb5e9eba10985e9c2ed69d7b4b83f
</td>
</tr>
<tr>
<td align="center"><b>SplitPoolAmount</b></td>
<td align="left"><pre>
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
       PoolSplit(uint256 OldPoolId, uint256 NewPoolId, uint256 NewAmount, address NewOwner)
</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x3c448f482b866eb8c379a3599d0555013a2396dde327a992d38267c28abdea19#eventlog">SplitPoolAmount</a></td>
<td>
    NewPoolCreated: 0x80ac7a24d80a7c119bd7e6e40364d3cfd66623092283dfabee4584c4f536488b
    PoolSplit: 0xe4405531a98bec87f6d7ad405109d4bbf17bf5fe025d4e0e0f7c8fdef60d65a7
</td>
</tr>
<tr>
<td align="center"><b>ApproveAllowance</b></td>
<td align="left"><pre>
       PoolApproval(uint256 PoolId, address Spender, uint256 Amount)
</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x947d2b2cede1496907c26dba9701a77aa98ecf8236c8210f721eba17b107b1af#eventlog">ApproveAllowance</a>
</td>
<td>
    PoolApproval: 0xef177b9f5ffc7f728510c5b4201368d1f257f367423c17a32f71f04f12ed90e1
</td>
</tr>
  <tr>
<td align="center"><b>SplitPoolAmountFrom</b></td>
<td align="left"><pre>
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
       PoolSplit(uint256 OldPoolId, uint256 NewPoolId, uint256 NewAmount, address NewOwner)</pre>
<td><a href="https://testnet.bscscan.com/tx/0xecf9e18a1013d9c8cd404f798b66152fd3499cff46f3f2938f060e064ee5ef0f#eventlog">SplitPoolAmountFrom</a>
</td>
<td>
    NewPoolCreated: 0x80ac7a24d80a7c119bd7e6e40364d3cfd66623092283dfabee4584c4f536488b
    PoolSplit: 0xe4405531a98bec87f6d7ad405109d4bbf17bf5fe025d4e0e0f7c8fdef60d65a7
</td>
</tr>
<tr>
<td align="center"><b>CreateNewPool</b></td>
<td align="left"><pre>
<b>if don't pay fee</b>
       TransferIn(uint256 Amount, address From, address Token)
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
<br>
<b>if pay fee with main coin</b>
       TransferIn(uint256 Amount, address From, address Token)
       TransferInETH(uint256 Amount, address From)
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
<br>
<b>if pay fee with erc20 </b>
       TransferIn(uint256 Amount, address From, address Token) 
       TransferIn(uint256 Amount, address From, address Token) 
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x480981aef6e4421edbaddce7c03764f09b168de82f37a51a42f0d4229b260dfc#eventlog">CreateNewPool</a>
</td>
<td>
    Transfer: 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef
    Approval: 0x8c5be1e5ebec7d5bd14f71427d1e84f3dd0314c0f7b2291e5b200ac8c7c3b925
    TransferIn: 0x1fecf4702e692891a7c2f0d328779b085efb5edd094fa5558bd5cd147a167922
    NewPoolCreated: 0x80ac7a24d80a7c119bd7e6e40364d3cfd66623092283dfabee4584c4f536488b
</td>
</tr>
<tr>
<td align="center"><b>CreateMassPools</b></td>
<td align="left"><pre>
<b>if don't pay fee</b>
       TransferIn(uint256 Amount, address From, address Token)
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
       MassPoolsCreated(uint256 FirstPoolId, uint256 LastPoolId)<br>
<b>if pay fee with main coin</b>
       TransferIn(uint256 Amount, address From, address Token)
       TransferInETH(uint256 Amount, address From)
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
       MassPoolsCreated(uint256 FirstPoolId, uint256 LastPoolId)
<br>
<b>if pay fee with erc20 </b>
       TransferIn(uint256 Amount, address From, address Token)
       TransferIn(uint256 Amount, address From, address Token)
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
       MassPoolsCreated(uint256 FirstPoolId, uint256 LastPoolId)
</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0xd0acd51a56bb7dcb4357a7c660ea82678cfa8542c2a7912c029aca1c6dea679e#eventlog">CreateMassPools</a></td>
<td>
    Transfer: 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef
    Approval: 0x8c5be1e5ebec7d5bd14f71427d1e84f3dd0314c0f7b2291e5b200ac8c7c3b925
    TransferIn: 0x1fecf4702e692891a7c2f0d328779b085efb5edd094fa5558bd5cd147a167922
    NewPoolCreated: 0x80ac7a24d80a7c119bd7e6e40364d3cfd66623092283dfabee4584c4f536488b
    MassPoolsCreated: 0xfed9136a20cf7e2f3f82ad9987d856cb6718d7c7def71593e6383dab1877eacd
</td>
</tr>
  <tr>
<td align="center"><b>CreatePoolsWrtTime</b></td>
<td align="left"><pre>
<b>if don't pay fee</b>
       TransferIn(uint256 Amount, address From, address Token)
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
       MassPoolsCreated(uint256 FirstPoolId, uint256 LastPoolId)<br>
<b>if pay fee with main coin</b>
       TransferIn(uint256 Amount, address From, address Token)
       TransferInETH(uint256 Amount, address From)
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
       MassPoolsCreated(uint256 FirstPoolId, uint256 LastPoolId)
<br>
<b>if pay fee with erc20 </b>
       TransferIn(uint256 Amount, address From, address Token)
       TransferIn(uint256 Amount, address From, address Token)
       NewPoolCreated(uint256 PoolId, address Token, uint256 StartTime, uint256 FinishTime, uint256 StartAmount, address Owner)
       MassPoolsCreated(uint256 FirstPoolId, uint256 LastPoolId)
</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0x4be6d53d04253b9d8c158856e819dc9d07ae3221f875c2769f5dfc286c1137c9#eventlog">CreatePoolsWrtTime</a></td>
<td>
    Transfer: 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef
    Approval: 0x8c5be1e5ebec7d5bd14f71427d1e84f3dd0314c0f7b2291e5b200ac8c7c3b925
    TransferIn: 0x1fecf4702e692891a7c2f0d328779b085efb5edd094fa5558bd5cd147a167922
    NewPoolCreated: 0x80ac7a24d80a7c119bd7e6e40364d3cfd66623092283dfabee4584c4f536488b
    MassPoolsCreated: 0xfed9136a20cf7e2f3f82ad9987d856cb6718d7c7def71593e6383dab1877eacd
</td>
</tr>
<tr>
<td align="center"><b>WithdrawToken</b></td>
<td align="left"><pre>
       TransferOut(uint256 Amount, address To, address Token)
       TokenWithdrawn(uint256 PoolId, address Recipient, uint256 Amount)
</pre></td>
<td><a href="https://testnet.bscscan.com/tx/0xaf0f7a210f70da871a85652539a3fb944604fa87f2ad588612e736fce9a255c7#eventlog">WithdrawToken</a></td>
<td>
    TransferOut: 0xe4d818e6f992efbd60db553f3edce819a199baec79a784b95c89bc8ee86f2584
    Transfer: 0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef
    TokenWithdrawn: 0x2d121a16681009646109f76ebe11dc6f1f7e08294e84d8eea3dfaff6c63a6247
</td>
</tr>
</tbody>
</table>