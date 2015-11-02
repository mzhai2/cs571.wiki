```
	public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
	{
		List<NLPNode> nodeList = new ArrayList<>();
		DEPNode d0 = (DEPNode) nodes[predicateID];
		List<DEPNode> l1 = d0.getSubNodeList();
		nodeList.addAll(l1);
		for (DEPNode ancestor : d0.getAncestorSet())
                     for (int i =0; i<ancestors.getDependentList();i++) {
                          DEPNode node = ancestors.getDependentList().get(i);
                          if (node != d0)
                               nodeList.add(node);
		return nodeList;
	}
```