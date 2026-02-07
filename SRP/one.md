SRP自定义渲染管线

在unity中创建CustomPipelineAsset,此文件用于创建Asset渲染管线资源,并配置渲染,这里是自定义渲染管线的主入口;
/*代码区*/
using UnityEngine;
using UnityEngine.Rendering;
//定义该渲染管线的名字
[CreateAssetMenu(menuName = "Custom Pipeline")]
public class CustomPipelineAsset : RenderPipelineAsset
{
    protected override RenderPipeline CreatePipeline()
    {
        return new CustomPipeline();
    }
}

在unity中创建CustomPipeline,此文件用于具体渲染；
/*代码区*/
using System.Collections.Generic;
using Custom_RP.RunTime;
using UnityEngine;
using UnityEngine.Rendering;

public class CustomPipeline : RenderPipeline
{
    //创建CameraRender类型对象
    private CameraRender render = new CameraRender();

    protected override void Render(ScriptableRenderContext context, Camera[] cameras)
    {
    }

    protected override void Render(ScriptableRenderContext context, List<Camera> cameras)
    {
        for(int i=0;i<cameras.Count;i++)
        {
            render.Render(context, cameras[i]);//这里面就是具体渲染的流程，不过这里单独写了个类
        }
    }
}

创建CustomRender,在这里这个文件里是真正具体的该管线如何执行渲染
/*代码区*/
//CustomRender的框架如下
pubic class CustomRender{
        ScriptableRenderContext context;
        Camera camera;

        public void Render(ScriptableRenderContext context,Camera camera){
            Setup();
            DrawSky();
            Smbuit();    
        }
        //配置渲染属性
        void Setup(){
            //这个方法可以帮助我们自动进行设置unity_MatrixVP矩阵和一些其他属性
            //使天空盒和其他场景可以被正确渲染
            context.SetupCameraProperties(camera);//不会进入GPU队列
        }
        void DrwaSky(){
            context.DrawSkybox(camera);
        }
        void Smbuit(){
            context.Smbuti();
        }
}
在执行到Smbuit之前都在CPU内执行,即在CPU中配置好顺序,这一部分被称为context的缓存延迟;
当Sumbuit被执行时,GPU开始工作,开始按照CPU中物体的顺序进行渲染;

到这里天空盒可以被正常渲染,之后在框架上进行补充，以便实现更多功能;

//添加命令缓冲区
