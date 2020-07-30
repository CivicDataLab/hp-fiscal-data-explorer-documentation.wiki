After discovering all the problems related to the accessibility of data in Himkosh, we started developing a pipeline to curate and clean the Himkosh data on a daily basis so that we can make the data much more consumable and easy to use.

## Data pipeline methodology:

To curate the data from _Himkosh's_ _eKosh_ section we followed the following steps by taking an example of district-wise expenditure:
* eKosh's [DDO wise expenditure](https://himkosh.hp.nic.in/treasuryportal/eKosh/ekoshddoquery.asp) section provides spending data for selected DDO's and treasuries on a daily basis.
* The data once queried from the DDO wise expenditure gets displayed in HTML format as shown below

<img src="https://github.com/CivicDataLab/hp-fiscal-data-explorer-documentation/blob/master/images/himkosh_data_rep/ddo_wise_exp.png" width="570" align="right">

  Description of columns:
  1. **DDODESC**: Drawing And Disbursing Officer's code and description
  1. **TRANSDATE**: The date of transaction
  1. **DM.MAJ.SM.MIN.SMN.BUD.VC.PN.SOE**: These are account heads. Account Heads are meant to represent the nature of the income or expenditure, these also represent hierarchial money flow. Full form of `DM.MAJ.SM.MIN.SMN.BUD.VC.PN.SOE` -> Demand, Major, SubMajor, Minor, SubMinor, Budget, Voted Charged, PlanNonPlan,Statement Of Expenditure
  1. **VOUCHER**
  1. **BILLS**: Number of bills generated for the transaction
  1. **GROSS**: Total Allotted amount
  1. **BTDED**: Book Transfer Deduduction
  1. **ATDED**: Account Transfer Deduction
  1. **NETPAYMENT**: Gross - (BTDED+ATDED)

* To add the descriptions of the above-mentioned account heads we curated the descriptions present across _eKosh_. You can find the mapping [here](https://drive.google.com/drive/folders/1NsJ4KLSRAyQC4PZCuINeImBZQQZMzBKP?usp=sharing)
* We ran scripts through the collected data to clean it and shape it in a form which is more consumable and storable. After cleaning the data had following fields
  1. **District**: Name of the district for which respective daily spending data is given	
  1. **Treasury_Code**: Every District has treasury through which it conducts transactions. Every Treasury has its own unique code
  1. **Treasury**: Description of above treasury code	
  1. **DDO_Code**: A Drawing and Disbursing Officer (DDO) is the officer responsible for drawing fund from Treasuries and disburse to proper recepients. This column proved a unique code of DDO	
  1. **DDO_Desc**: Description of the code
  1. **Account Heads Code(demand, major,sub_major, minor, sub_minor, budget)**: Account Heads are meant to represent the nature of the income or expenditure, these also represent hierarchical money flow
  1. **Account Heads Description(demand_desc,major_desc,sub_major_desc, minor_desc, sub_minor_desc, budget)**: Descriptions of above account heads	
  1. **TRANSDATE**: Date of Transaction
  1. **Voucher**:	
  1. **BILLS**: Number of bills in transaction
  1. **GROSS**: Total allotted amount
  1. **AGDED**: Account Transfer Deduction
  1. **BTDED**: Book Transfer Deduction
  1. **NETPAYMENT**: Gross - (BTDED-AGDED)

  Things that got added in the data after the script
    1. Mapped treasuries to there districts
    1. Added descriptions of the account heads
    1. Flatten the hierarchical structure of data
  Example of the dataset:

* After manipulating the data, we validated the prepared data using manual and automated approaches as follows:
  1. Take a subset of data from a prepared dataset of specific DDO and queried the same from _eKosh_ to match the values.
  2. Queried the dataset for a particular time range from both prepared and eKosh data to match the values #Pree and Arun please add

* To serve the data to the visualisations we developed open APIs in the format required by visualisations
* The data is represented in the following format in tool

<p align = "center">
<img src="https://github.com/CivicDataLab/hp-fiscal-data-explorer-documentation/blob/master/images/hpfde_images/exp_district_wise_hpfde_1.png" width="550">
</p>

* As the data is uploaded daily on eKosh of daily spending and receipts, we automated all the steps mentioned above using open source [Apache Airflow](https://airflow.apache.org/). 

***


 

