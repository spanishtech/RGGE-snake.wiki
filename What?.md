`
		// Works
		RenderingUtils.getRenderingUtils().drawString(100, 100, "CAPTAIN", Color.white);
		
		// Doesn't work
		setRenderingUtils(RenderingUtils.getRenderingUtils());
		getRenderingUtils().drawQuad((int)getPosX(), (int)getPosY(), (int)getPosX()+(int)getSizeX(), (int)getPosY()+(int)getSizeY(), Color.cyan);
		getRenderingUtils().drawString((int)getPosX()+(int)(getSizeX()/2), (int)getPosY()+(int)(getSizeY()/2), getButtonText(), Color.white);
`