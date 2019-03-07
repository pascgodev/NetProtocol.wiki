### Net:

```
MagicNetIdentification = 0x0A043580 // mainnet // Unix timestamp 168048000 ... It's Albert birthdate!
                         0x04000000 // testnet
NetProtocol_Available  = 0x0009
NetProtocol_Version    = 0x0009
```

### Data:

three types:
```
MagicRequest  = 0x0001
MagicResponse = 0x0002
MagicAutoSend = 0x0003
```

#### Structure

WARNING: timestamp stands on seconds


```
Request
| 4 Bytes                  | 2 Bytes | 2 Bytes   | 2 Bytes | 4 Bytes    | 2 Bytes             | 2 Bytes               | 4 Bytes              | DataBuffer.Size |
| MagicNetIdentification   | 0x0001  | operation | 0       | request_id | NetProtocol_Version | NetProtocol_Available | DataBuffer.Size or 0 | DataBuffer      |

Response
| 4 Bytes                  | 2 Bytes | 2 Bytes   | 2 Bytes | 4 Bytes    | 2 Bytes             | 2 Bytes               | 4 Bytes              | DataBuffer.Size |
| MagicNetIdentification   | 0x0002  | operation | errcode | request_id | NetProtocol_Version | NetProtocol_Available | DataBuffer.Size or 0 | DataBuffer      |

AutoSend
| 4 Bytes                  | 2 Bytes | 2 Bytes   | 2 Bytes | 4 Bytes | 2 Bytes             | 2 Bytes               | 4 Bytes              | DataBuffer.Size |
| MagicNetIdentification   | 0x0003  | operation | errcode | 0       | NetProtocol_Version | NetProtocol_Available | DataBuffer.Size or 0 | DataBuffer      |
```

#### The 'operation'

```

NetOp_Hello                     = 0x0001 // Sends my last operationblock + servers. Receive last operationblock + servers + same operationblock number of sender

data(Send_Hello): 

| NetServer.Active? | ConnectionPublicKey | Current Unix Timestamp | Last Operations Block (Latest Local Block?) | Number of Valid Node Servers Addresses | Node Servers Address 0 ... N(<=10)        |
| 2 Bytes           | AnsiString          | 4 Bytes                | Unknown                                     | 4 Bytes                                |  | 2 Bytes | 4 Bytes                    | | 
| port or 0         | publickey           | timestamp              |                                             | up to 10                               |  | port    | last_connection(timestamp) | |


| NodeVersion                                 | TNode.Node.Bank.SafeBox.WorkSum                                                           |
| AnsiString                                  | size of WorkSum                                                                           |
| string result of function TNode.NodeVersion | FWorkSum = FWorkSum + block.blockchainInfo.compact_target, in my opinion its same to diff |

-----------------------------------------

NetOp_Error                     = 0x0002

data(SendError):

| Error Text in String |
| AnsiString           |
| error_text           |

-----------------------------------------

NetOp_Message                   = 0x0003

data(Send_Message)

| FClientPublicKey encrypted TheMessage |
| AnsiString                            |
| encrypted message                     |

-----------------------------------------

NetOp_GetBlockHeaders           = 0x0005 // Sends from and to. Receive a number of OperationsBlock to check

data(Do_GetOperationsBlock)

-----------------------------------------

NetOp_GetBlocks                 = 0x0010

data(Do_GetOperationsBlock)

-----------------------------------------

NetOp_NewBlock                  = 0x0011
⬇
NetOp_NewBlock_Fast_Propagation = 0x0012 // New V4 protocol: Allows PIP-0015 Fast block propagation

data(Send_NewBlockFound)

-----------------------------------------

NetOp_GetBlockchainOperations   = 0x0013 // New V4 protocol: Allows PIP-0015 Fast block propagation

for handler(DoProcess_GetBlockchainOperations_Request) only

-----------------------------------------

NetOp_AddOperations             = 0x0020



NetOp_GetSafeBox                = 0x0021 // V2 Protocol: Allows to send/receive Safebox in chunk parts

NetOp_GetPendingOperations      = 0x0030 // Obtain pending operations
NetOp_GetAccount                = 0x0031 // Obtain account info
NetOp_GetPubkeyAccounts         = 0x0032 // Obtain public key accounts

NetOp_Reserved_Start            = 0x1000 // This will provide a reserved area
NetOp_Reserved_End              = 0x1FFF // End of reserved area
NetOp_ERRORCODE_NOT_IMPLEMENTED = 0x00FF // This will be error code returned when using Reserved area and Op is not implemented
```

#### The 'errcode'
```
NetError_InvalidProtocolVersion = 0x0001
NetError_IPBlackListed          = 0x0002
NetError_NotFound               = 0x0003
NetError_InvalidDataBufferInfo  = 0x0010
NetError_InternalServerError    = 0x0011
NetError_InvalidNewAccount      = 0x0012
NetError_SafeboxNotFound        = 0x0020
NetError_NotAvailable           = 0x0021
```
