`        public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)`
        `{`
            `List<DEPNode> nodeList = new ArrayList<>();`
            `DEPNode d0 = (DEPNode) nodes[predicateID];`
            `List<DEPNode> l1 = (List<DEPNode>)d0.getSubNodeList();`
            `nodeList.addAll(l1);`
            `for (DEPNode ancestor : d0.getAncestorSet()) {`
                `for (int i = 0; i < ancestor.getDependentList().size(); i++) {`
                    `DEPNode node = ancestor.getDependentList().get(i);`
                    `if (node != d0)`
                        `nodeList.add(node);`
                `}`
            `}`
            `return (List<NLPNode>)nodeList;`
        `}`