    public double getF1(NERNode[] gold, NERNode[] sys)
    {
        int correct = 0, predict = 0, total = 0;

        for(int i = 0; i < gold.length; i++){
            String predicted = sys[i].getNamedEntityTag();
            String true = gold[i].getNamedEntityTag(); 
            if(true != null) total++;
            if(predicted != null) {
                predict++;
                if(predicted.isNamedEntityTag(true))
                    correct++;
            }
        }
        double p = correct/predict;
        double r = correct/total;
        return 2*p*r/(p+r);
    }