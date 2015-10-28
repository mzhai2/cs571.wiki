```
	public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
	{
		List<NLPNode> nodeList = new ArrayList<>();
		for (NLPNode node : nodes) {
			DEPNode d0 = (DEPNode) node;
			List<DEPNode> l1 = d0.getSubNodeList();
			nodeList.addAll(l1);
			for (DEPNode d1 : l1) {
				List<DEPNode> l2 = d1.getSubNodeList();
				nodeList.addAll(l2);
				for (DEPNode d2 : l2) {
					List<DEPNode> l3 = d2.getSubNodeList();
					nodeList.addAll(l3);
				}
			}
			for (DEPNode ancestor : d0.getAncestorSet())
				ancestor.getDependentList();
		}
		return nodeList;
	}
```