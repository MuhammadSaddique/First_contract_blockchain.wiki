// SPDX-License-Identifier: GPL-3.0
pragma solidity ^0.8.0;

contract Mycontract{
    // state variable
    uint256 public myInt = 1;
    uint public myUint = 1;
    uint256 public myUint256 = 1;
    uint8 public myUint8 = 1;

    string public myString = "Hello world!";
    bytes32 public myBytes =  "Hello world!";
    address public myAddress = 0x5B38Da6a701c568545dCfcB03FcB875f56beddC4;
   struct  MyStruct{

       uint256 myUint ;
        string myString;
   } 

       MyStruct public myStruct = MyStruct(1,"Hello world!");

       // local variable    
       function getValue() public pure returns(uint){
           uint value =1;
           return value;
       }

   }
