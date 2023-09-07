## **1. Add your SMILES data:**

### a) Manually
 
To add a new SMILES string to the prediction, click the [+ Add Smiles]-button. This will add a new text box to the prediction list. Enter your smiles string and save it using the save symbol on the right:

![image](https://github.com/MGlauer/Toxifier/assets/7835111/d65952e7-f1ab-444c-b4c2-74ad96d828e3)

### b) Upload

You can also upload a text file containing one smile string per line. Click [Upload file] and select the respective file. Toxifier will automatically insert those into the table. Please note that the current live version of Toxifier is a demo server with limited compute power. It may not be able to process large batches of data in a quick fashion. 

## **2. Submit your smiles strings**: 
Press the [-> Predict Toxicity] button to get toxicity predictions. Note that you will only get predictions for saved smiles strings that have been saved using the save button.

![image](https://github.com/MGlauer/Toxifier/assets/7835111/2d4741ee-0be4-4b60-9104-571f1c8d491e)

## **3. Download results**:

You can download a machine-readable representation of the result by pressing the [Download JSON] button. The result for above predictions will be represented as follows:
```
[
    {"smiles":"CCOc1ccc2nc(S(N)(=O)=O)sc2c1","direct_parents":[2,4,7,10],"predicted_parents":[2,4,7,10]},
    {"smiles":"C(=O)(=O)","direct_parents":[12],"predicted_parents":[12]}
]
```
Note that different kinds of toxicity are encoded using indices as follows:

| Index | Toxicity Label | 
-- | --
0 | "NR-AR"
1 | "NR-AR-LBD"
2 | "NR-AhR"
3 | "NR-Aromatase"
4 | "NR-ER"
5 | "NR-ER-LBD"
6 | "NR-PPAR-gamma"
7 | "SR-ARE"
8 | "SR-ATAD5"
9 | "SR-HSE"
10 | "SR-MMP"
11 | "SR-p53"
12 | "No prediction"
