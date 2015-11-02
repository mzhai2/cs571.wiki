```
	public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
	{
		List<NLPNode> nodeList = new ArrayList<>();
		DEPNode d0 = (DEPNode) nodes[predicateID];
		List<DEPNode> l1 = d0.getSubNodeList();
		nodeList.addAll(l1);
		for (DEPNode ancestor : d0.getAncestorSet())
		     nodeList.addAll(ancestor.getDependentList());
	
		return nodeList;
	}
```